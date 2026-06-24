# HostKube — Complete Kubernetes Hosting Platform

Self-hosted website hosting platform — Kind (Kubernetes in Docker) pe chalti hai.
Dashboard se sirf site name daalo — **turant live, koi hosts file nahi, koi manual DNS nahi.**

---

## Architecture

```
[Browser / curl]
      |
      | http://<VM-IP>:9090
      v
[LXC VM — Ubuntu 24.04]
      |
      | Kind extraPortMapping: containerPort:80 → hostPort:9090
      v
[Kind Control-Plane Node]
      |
      v
[Nginx Ingress Controller]
      |
      | Host header routing (nip.io DNS)
      v
[PHP+Nginx Sidecar Pod]   [PHP+Nginx Sidecar Pod]   ...
  site1.IP.nip.io           site2.IP.nip.io
```

**Tech Stack:**
- **LXC** — VM isolation (host pe)
- **Docker** — Kind ka engine
- **Kind v0.29** — Kubernetes in Docker (3 nodes)
- **Nginx Ingress** — Domain-based routing
- **PHP 8.2 + Nginx** — Website runtime (sidecar)
- **nip.io** — Free wildcard DNS (zero config)
- **Flask 5000** — Web dashboard

---

## Part 1: LXC VM Banao (Host Machine Pe)

```bash
# Host pe run karo
lxc launch ubuntu:24.04 k8s-hosting-vm --vm \
  -c limits.cpu=4 \
  -c limits.memory=8GB

# VM mein enter karo
lxc exec k8s-hosting-vm -- sudo --user ubuntu --login
```

---

## Part 2: VM Andar — System Update

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git net-tools python3 python3-pip
pip3 install flask --break-system-packages
```

---

## Part 3: Docker + Kind + kubectl Install

Ye script save karo aur chalao:

```bash
cat > ~/install-deps.sh << 'SCRIPT'
#!/bin/bash
set -e
set -o pipefail
echo "Starting installation of Docker, Kind, and kubectl..."

# 1. Docker
if ! command -v docker &>/dev/null; then
  echo "Installing Docker..."
  sudo apt-get update -y
  sudo apt-get install -y docker.io
  sudo usermod -aG docker "$USER"
  echo "Docker installed."
else
  echo "Docker already installed."
fi

# 2. Kind
if ! command -v kind &>/dev/null; then
  echo "Installing Kind..."
  ARCH=$(uname -m)
  if [ "$ARCH" = "x86_64" ]; then
    curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.29.0/kind-linux-amd64
  elif [ "$ARCH" = "aarch64" ]; then
    curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.29.0/kind-linux-arm64
  else
    echo "Unsupported architecture: $ARCH"; exit 1
  fi
  chmod +x ./kind
  sudo mv ./kind /usr/local/bin/kind
  echo "Kind installed."
else
  echo "Kind already installed."
fi

# 3. kubectl
if ! command -v kubectl &>/dev/null; then
  echo "Installing kubectl..."
  ARCH=$(uname -m)
  VERSION=$(curl -Ls https://dl.k8s.io/release/stable.txt)
  if [ "$ARCH" = "x86_64" ]; then
    curl -Lo ./kubectl "https://dl.k8s.io/release/${VERSION}/bin/linux/amd64/kubectl"
  elif [ "$ARCH" = "aarch64" ] || [ "$ARCH" = "arm64" ]; then
    curl -Lo ./kubectl "https://dl.k8s.io/release/${VERSION}/bin/linux/arm64/kubectl"
  else
    echo "Unsupported architecture: $ARCH"; exit 1
  fi
  chmod +x ./kubectl
  sudo mv ./kubectl /usr/local/bin/kubectl
  echo "kubectl installed."
else
  echo "kubectl already installed."
fi

echo ""
echo "Installed Versions:"
docker --version
kind --version
kubectl version --client --output=yaml
echo "Installation complete!"
SCRIPT

chmod +x ~/install-deps.sh
bash ~/install-deps.sh

# Docker group activate karo (logout/login ki jagah)
newgrp docker
```

---

## Part 4: Project Directory Structure Banao

```bash
mkdir -p ~/kind-hosting/k8s-hosting-platform/{01-infrastructure/namespaces,02-ingress-controller/haproxy,03-storage-engine/nfs-bridge,04-database/mysql,05-user-sites/php-template,06-automation-scripts}
cd ~/kind-hosting
```

---

## Part 5: Kind Cluster Config

```bash
cat > ~/kind-hosting/kind-config.yml << 'YAML'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: lp-cluster
nodes:
- role: control-plane
  image: kindest/node:v1.35.0
  extraPortMappings:
  - containerPort: 80
    hostPort: 9090
    protocol: TCP
  - containerPort: 443
    hostPort: 9443
    protocol: TCP
- role: worker
  image: kindest/node:v1.35.0
- role: worker
  image: kindest/node:v1.35.0
YAML
```

---

## Part 6: Kind Cluster Create Karo

```bash
cd ~/kind-hosting
kind create cluster --config kind-config.yml

# Verify — 3 nodes dikhne chahiye
kubectl get nodes
```

Expected output:
```
NAME                       STATUS   ROLES           AGE   VERSION
lp-cluster-control-plane   Ready    control-plane   1m    v1.35.0
lp-cluster-worker          Ready    <none>          1m    v1.35.0
lp-cluster-worker2         Ready    <none>          1m    v1.35.0
```

---

## Part 7: Namespaces

```bash
cat > ~/kind-hosting/k8s-hosting-platform/01-infrastructure/namespaces/apps.yml << 'YAML'
apiVersion: v1
kind: Namespace
metadata:
  name: apps
YAML

cat > ~/kind-hosting/k8s-hosting-platform/01-infrastructure/namespaces/ingress.yml << 'YAML'
apiVersion: v1
kind: Namespace
metadata:
  name: ingress
YAML

cat > ~/kind-hosting/k8s-hosting-platform/01-infrastructure/namespaces/database.yml << 'YAML'
apiVersion: v1
kind: Namespace
metadata:
  name: database
YAML

cat > ~/kind-hosting/k8s-hosting-platform/01-infrastructure/namespaces/monitoring.yml << 'YAML'
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring
YAML

cat > ~/kind-hosting/k8s-hosting-platform/01-infrastructure/namespaces/storage.yml << 'YAML'
apiVersion: v1
kind: Namespace
metadata:
  name: storage
YAML

kubectl apply -f ~/kind-hosting/k8s-hosting-platform/01-infrastructure/namespaces/
```

---

## Part 8: Nginx Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Ready hone ka wait karo (1-2 min lagenge)
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Verify
kubectl get pods -n ingress-nginx
```

---

## Part 9: PHP Site Template Files

### ConfigMap (Nginx Config)

```bash
cat > ~/kind-hosting/k8s-hosting-platform/05-user-sites/php-template/configmap.yml << 'YAML'
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
  namespace: apps
data:
  default.conf: |
    server {
        listen 80;
        root /usr/share/nginx/html;
        index index.php index.html;
        location ~ \.php$ {
            fastcgi_pass 127.0.0.1:9000;
            fastcgi_index index.php;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME /var/www/html$fastcgi_script_name;
        }
    }
YAML
```

### Deployment

```bash
cat > ~/kind-hosting/k8s-hosting-platform/05-user-sites/php-template/deployment.yml << 'YAML'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-app-template
  namespace: apps
spec:
  replicas: 1
  selector:
    matchLabels:
      app: php-app
  template:
    metadata:
      labels:
        app: php-app
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        volumeMounts:
        - name: webroot
          mountPath: /usr/share/nginx/html
        - name: nginx-config
          mountPath: /etc/nginx/conf.d
      - name: php
        image: php:8.2-fpm-alpine
        volumeMounts:
        - name: webroot
          mountPath: /var/www/html
      volumes:
      - name: webroot
        emptyDir: {}
      - name: nginx-config
        configMap:
          name: nginx-config
YAML
```

### Service

```bash
cat > ~/kind-hosting/k8s-hosting-platform/05-user-sites/php-template/service.yml << 'YAML'
apiVersion: v1
kind: Service
metadata:
  name: php-app-service
  namespace: apps
spec:
  selector:
    app: php-app
  ports:
  - port: 80
    targetPort: 80
YAML
```

### Ingress

```bash
cat > ~/kind-hosting/k8s-hosting-platform/05-user-sites/php-template/ingress.yml << 'YAML'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: php-app-ingress
  namespace: apps
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: mytestsite.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: php-app-service
            port:
              number: 80
YAML
```

### Sab Apply Karo

```bash
kubectl apply -f ~/kind-hosting/k8s-hosting-platform/05-user-sites/php-template/
```

---

## Part 10: create-site.sh Automation Script

```bash
cat > ~/kind-hosting/k8s-hosting-platform/06-automation-scripts/create-site.sh << 'SCRIPT'
#!/bin/bash
DOMAIN=$1
if [ -z "$DOMAIN" ]; then
  echo "Usage: ./create-site.sh example.com"
  exit 1
fi

SITE_NAME=$(echo $DOMAIN | tr '.' '-')
echo "Provisioning: $DOMAIN"

# Deployment
kubectl apply -f - <<YAML
apiVersion: apps/v1
kind: Deployment
metadata:
  name: site-$SITE_NAME
  namespace: apps
spec:
  replicas: 1
  selector:
    matchLabels:
      app: site-$SITE_NAME
  template:
    metadata:
      labels:
        app: site-$SITE_NAME
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        volumeMounts:
        - name: webroot
          mountPath: /usr/share/nginx/html
        - name: nginx-config
          mountPath: /etc/nginx/conf.d
      - name: php
        image: php:8.2-fpm-alpine
        volumeMounts:
        - name: webroot
          mountPath: /var/www/html
      volumes:
      - name: webroot
        emptyDir: {}
      - name: nginx-config
        configMap:
          name: nginx-config
YAML

# Service
kubectl apply -f - <<YAML
apiVersion: v1
kind: Service
metadata:
  name: svc-$SITE_NAME
  namespace: apps
spec:
  selector:
    app: site-$SITE_NAME
  ports:
  - port: 80
    targetPort: 80
YAML

# Ingress
kubectl apply -f - <<YAML
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-$SITE_NAME
  namespace: apps
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: $DOMAIN
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: svc-$SITE_NAME
            port:
              number: 80
YAML

# Pod ready hone ka wait
echo "Waiting for pod..."
kubectl wait --for=condition=ready pod \
  -l app=site-$SITE_NAME \
  -n apps --timeout=60s

# Welcome page inject karo
POD=$(kubectl get pod -n apps -l app=site-$SITE_NAME \
  -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n apps $POD -c php -- sh -c \
  "echo '<?php echo \"<h1>Welcome to $DOMAIN</h1><p>Hosted on HostKube</p>\";' \
  > /var/www/html/index.php"

echo ""
echo "LIVE: $DOMAIN"
echo "Test: curl -H 'Host: $DOMAIN' http://localhost:9090"
SCRIPT

chmod +x ~/kind-hosting/k8s-hosting-platform/06-automation-scripts/create-site.sh
```


---

## Part 11: Flask Dashboard (dashboard.py)

Ye command VM pe run karo:

```bash
python3 -c "
code = open('/dev/stdin').read()
open('/home/ubuntu/kind-hosting/k8s-hosting-platform/06-automation-scripts/dashboard.py','w').write(code)
print('Saved!')
" << 'PY'
from flask import Flask, request, render_template_string, redirect
import subprocess
app = Flask(__name__)
VM_IP = subprocess.getoutput("hostname -I | awk '{print \$1}'").strip()
HTML = """<!DOCTYPE html><html><head><title>HostKube</title>
<style>
body{font-family:sans-serif;background:#0f172a;color:#f8fafc;padding:40px}
.c{max-width:900px;margin:auto} h1{color:#38bdf8}
.sub{color:#94a3b8;font-size:13px;margin-bottom:28px}
.card{background:#1e293b;padding:24px;border-radius:12px;border:1px solid #334155;margin-bottom:20px}
.card h2{color:#38bdf8;font-size:15px;margin-bottom:14px}
input{background:#0f172a;border:1px solid #334155;color:white;padding:10px;width:280px;border-radius:8px}
button{background:#0ea5e9;color:white;border:none;padding:10px 22px;border-radius:8px;cursor:pointer;margin-left:8px}
pre{background:#0f172a;color:#4ade80;padding:14px;border-radius:8px;font-size:12px;line-height:1.6}
table{width:100%;border-collapse:collapse;font-size:13px}
th{color:#94a3b8;padding:8px;border-bottom:1px solid #334155;text-align:left}
td{padding:10px 8px;border-bottom:1px solid #0f172a}
.live{background:#14532d;color:#4ade80;padding:2px 10px;border-radius:20px;font-size:11px;font-weight:700}
a.lk{color:#38bdf8;text-decoration:none;font-size:12px}
</style></head><body><div class="c">
<h1>HostKube Manager</h1>
<p class="sub">VM: <b style="color:#fbbf24">{{ ip }}</b> | nip.io DNS — hosts file ki zaroorat nahi!</p>
<div class="card"><h2>Deploy New Site</h2>
<form action="/deploy" method="post">
<input name="domain" placeholder="myshop" required>
<button>Provision</button></form>
<p style="color:#475569;font-size:12px;margin-top:8px">URL: http://myshop.{{ ip }}.nip.io:9090</p>
</div>
<div class="card"><h2>Live Sites</h2>
<table><tr><th>Name</th><th>Domain</th><th>URL</th><th>Status</th></tr>
{% for s in sites %}<tr>
<td>{{ s.name }}</td><td style="color:#94a3b8">{{ s.domain }}</td>
<td><a class="lk" href="http://{{ s.domain }}:9090" target="_blank">Open</a></td>
<td><span class="live">LIVE</span></td></tr>
{% endfor %}</table></div>
<div class="card"><h2>Cluster Health</h2><pre>{{ pods }}</pre></div>
</div></body></html>"""
@app.route("/")
def index():
    raw = subprocess.getoutput("kubectl get ingress -n apps --no-headers 2>/dev/null")
    sites = []
    for line in raw.strip().split("\n"):
        parts = line.split()
        if len(parts) >= 3:
            sites.append({"name": parts[0], "domain": parts[2]})
    pods = subprocess.getoutput("kubectl get pods -A --no-headers | grep apps")
    return render_template_string(HTML, sites=sites, pods=pods, ip=VM_IP)
@app.route("/deploy", methods=["POST"])
def deploy():
    name = request.form.get("domain", "").strip()
    if not name:
        return redirect("/")
    nip = f"{name}.{VM_IP}.nip.io"
    subprocess.run(f"/home/ubuntu/kind-hosting/k8s-hosting-platform/06-automation-scripts/create-site.sh {nip}", shell=True)
    url = f"http://{nip}:9090"
    return f'<html><body style="background:#0f172a;color:#f8fafc;font-family:sans-serif;padding:60px;text-align:center"><h2 style="color:#4ade80">LIVE!</h2><p style="margin:20px 0;font-size:18px"><a href="{url}" style="color:#38bdf8" target="_blank">{url}</a></p><a href="/" style="color:#94a3b8">Back</a></body></html>'
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=False)
PY
```

---

## Part 12: Systemd Service

```bash
sudo tee /etc/systemd/system/hosting-dashboard.service << 'EOF'
[Unit]
Description=HostKube Hosting Dashboard
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/kind-hosting/k8s-hosting-platform/06-automation-scripts/
ExecStart=/usr/bin/python3 /home/ubuntu/kind-hosting/k8s-hosting-platform/06-automation-scripts/dashboard.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target

---

## Part 11: Flask Dashboard (dashboard.py)

VM pe seedha ye python command chalao:

```bash
python3 - << 'ENDPY'
code = """from flask import Flask, request, render_template_string, redirect
import subprocess
app = Flask(__name__)
VM_IP = subprocess.getoutput("hostname -I | awk '{print $1}'").strip()
HTML = open('/dev/null').read()  # placeholder
@app.route('/')
def index():
    raw = subprocess.getoutput('kubectl get ingress -n apps --no-headers 2>/dev/null')
    sites = []
    for line in raw.strip().split('\\n'):
        parts = line.split()
        if len(parts) >= 3:
            sites.append({'name': parts[0], 'domain': parts[2]})
    pods = subprocess.getoutput('kubectl get pods -A --no-headers | grep apps')
    return render_template_string(HTML, sites=sites, pods=pods, ip=VM_IP)
@app.route('/deploy', methods=['POST'])
def deploy():
    name = request.form.get('domain', '').strip()
    if not name: return redirect('/')
    nip = f'{name}.{VM_IP}.nip.io'
    subprocess.run(f'/home/ubuntu/kind-hosting/k8s-hosting-platform/06-automation-scripts/create-site.sh {nip}', shell=True)
    url = f'http://{nip}:9090'
    return f'<html><body style="background:#0f172a;color:#f8fafc;padding:60px;text-align:center"><h2 style="color:#4ade80">LIVE!</h2><p><a href="{url}" style="color:#38bdf8">{url}</a></p><a href="/" style="color:#94a3b8">Back</a></body></html>'
if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=False)
"""
with open('/home/ubuntu/kind-hosting/k8s-hosting-platform/06-automation-scripts/dashboard.py','w') as f:
    f.write(code)
print("Saved!")
ENDPY
```

> **Note:** Ye ek basic placeholder hai. Working dashboard already VM pe hai — usse use karo.

---

## Part 12: Systemd Service

```bash
sudo tee /etc/systemd/system/hosting-dashboard.service << 'EOF'
[Unit]
Description=HostKube Hosting Dashboard
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/kind-hosting/k8s-hosting-platform/06-automation-scripts/
ExecStart=/usr/bin/python3 /home/ubuntu/kind-hosting/k8s-hosting-platform/06-automation-scripts/dashboard.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable hosting-dashboard.service
sudo systemctl start hosting-dashboard.service
sudo systemctl status hosting-dashboard.service
```

---

## Part 13: Verify Karo

```bash
VM_IP=$(hostname -I | awk '{print $1}')

# Test site deploy
~/kind-hosting/k8s-hosting-platform/06-automation-scripts/create-site.sh testsite.$VM_IP.nip.io

# Curl verify
curl -i -H "Host: testsite.$VM_IP.nip.io" http://localhost:9090

# Dashboard URL
echo "Dashboard: http://$VM_IP:5000"
```

---

## Part 14: Reboot Recovery Script

```bash
cat > ~/kind-hosting/restart-after-reboot.sh << 'SCRIPT'
#!/bin/bash
echo "Restarting HostKube platform..."
cd ~/kind-hosting
kind create cluster --config kind-config.yml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
kubectl apply -f k8s-hosting-platform/01-infrastructure/namespaces/
kubectl apply -f k8s-hosting-platform/05-user-sites/php-template/
echo "Done!"
echo "Dashboard: http://$(hostname -I | awk '{print $1}'):5000"
SCRIPT
chmod +x ~/kind-hosting/restart-after-reboot.sh
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Connection reset` | `kubectl get pods -n ingress-nginx` |
| `404 Not Found` | `kubectl get ingress -n apps` |
| Pod `Pending` | `kubectl describe pod -n apps <name>` |
| Dashboard down | `sudo systemctl restart hosting-dashboard.service` |
| Reboot ke baad sab gaya | `~/kind-hosting/restart-after-reboot.sh` chalao |

---

## Quick Commands

```bash
kubectl get pods -A                               # Sab pods
kubectl get ingress -n apps                       # Live sites  
kubectl get nodes                                 # Cluster nodes
kind get clusters                                 # Kind clusters
sudo systemctl restart hosting-dashboard          # Dashboard restart
kubectl delete deploy,svc,ingress --all -n apps   # Sab sites reset
```

---

## Important Notes

- Sites **port 9090** pe accessible hain: `http://sitename.<IP>.nip.io:9090`
- **nip.io** free public DNS service hai — VM ko internet chahiye
- **EmptyDir** use ho raha hai — pod restart pe website files reset ho jaati hain
- Production ke liye NFS/PersistentVolume setup karo
- Kind cluster **reboot survive nahi karta** — `restart-after-reboot.sh` use karo
