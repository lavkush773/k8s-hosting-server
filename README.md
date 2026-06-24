# HostKube — Kubernetes Hosting Platform

Self-hosted website hosting platform — Kind (Kubernetes in Docker) pe chalti hai. Dashboard se domain daalo, site turant live!

---

## Architecture

```
Browser → LXC VM :9090 → Nginx Ingress → PHP+Nginx Pod
                               ↑
                     Kind Cluster (3 nodes)
```

**Stack:** Kind + Nginx Ingress + PHP 8.2 + Nginx + nip.io DNS + Flask Dashboard

---

## Part 1: LXC VM Setup (Host Pe)

```bash
lxc launch ubuntu:24.04 k8s-hosting-vm --vm \
  -c limits.cpu=4 \
  -c limits.memory=8GB

lxc exec k8s-hosting-vm -- bash
```

---

## Part 2: Dependencies Install

```bash
# System update
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git net-tools python3 python3-pip

# Flask
pip3 install flask --break-system-packages

# Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker ubuntu
newgrp docker

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -sL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.27.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
```

---

## Part 3: Project Structure

```bash
mkdir -p ~/kind-hosting/k8s-hosting-platform/{01-infrastructure/namespaces,05-user-sites/php-template,06-automation-scripts}
cd ~/kind-hosting
```

---

## Part 4: Kind Cluster

```bash
cat > kind-config.yml << 'YAML'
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

kind create cluster --config kind-config.yml
kubectl get nodes
```

---

## Part 5: Namespaces

```bash
for ns in apps database ingress monitoring storage; do
  kubectl create namespace $ns
done
```

---

## Part 6: Nginx Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

---

## Part 7: PHP Template ConfigMap

```bash
cat > k8s-hosting-platform/05-user-sites/php-template/configmap.yml << 'YAML'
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

kubectl apply -f k8s-hosting-platform/05-user-sites/php-template/configmap.yml
```

---

## Part 8: create-site.sh Script

```bash
cat > k8s-hosting-platform/06-automation-scripts/create-site.sh << 'SCRIPT'
#!/bin/bash
DOMAIN=$1
[ -z "$DOMAIN" ] && echo "Usage: ./create-site.sh domain.com" && exit 1

SITE_NAME=$(echo $DOMAIN | tr '.' '-')
echo "Provisioning: $DOMAIN"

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

kubectl wait --for=condition=ready pod -l app=site-$SITE_NAME -n apps --timeout=60s

POD=$(kubectl get pod -n apps -l app=site-$SITE_NAME -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n apps $POD -c php -- sh -c \
  "echo '<?php echo \"<h1>Welcome to $DOMAIN</h1>\";' > /var/www/html/index.php"

echo "LIVE: $DOMAIN"
echo "Test: curl -H 'Host: $DOMAIN' http://localhost:9090"
SCRIPT

chmod +x k8s-hosting-platform/06-automation-scripts/create-site.sh
```

---

## Part 9: Flask Dashboard

```bash
python3 -c "
content = open('/dev/stdin').read()
open('k8s-hosting-platform/06-automation-scripts/dashboard.py', 'w').write(content)
print('dashboard.py saved!')
" << 'PYEOF'
from flask import Flask, request, render_template_string, redirect
import subprocess

app = Flask(__name__)
VM_IP = subprocess.getoutput("hostname -I | awk '{print $1}'").strip()

HTML = """<!DOCTYPE html>
<html><head><title>HostKube</title>
<style>
body{font-family:sans-serif;background:#0f172a;color:#f8fafc;padding:40px}
.c{max-width:900px;margin:auto}
h1{color:#38bdf8}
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
</style></head>
<body><div class="c">
<h1>HostKube Manager</h1>
<p class="sub">VM: <b style="color:#fbbf24">{{ ip }}</b> | nip.io — hosts file ki zaroorat nahi!</p>
<div class="card"><h2>Deploy New Site</h2>
<form action="/deploy" method="post">
<input name="domain" placeholder="myshop" required>
<button>Provision</button>
</form>
<p style="color:#475569;font-size:12px;margin-top:8px">URL: http://myshop.{{ ip }}.nip.io:9090</p>
</div>
<div class="card"><h2>Live Sites</h2>
<table><tr><th>Name</th><th>Domain</th><th>URL</th><th>Status</th></tr>
{% for s in sites %}
<tr><td>{{ s.name }}</td><td style="color:#94a3b8">{{ s.domain }}</td>
<td><a class="lk" href="http://{{ s.domain }}:9090" target="_blank">Open</a></td>
<td><span class="live">LIVE</span></td></tr>
{% endfor %}
</table></div>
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
    return f'<html><body style="background:#0f172a;color:#f8fafc;font-family:sans-serif;padding:60px;text-align:center"><h2 style="color:#4ade80">LIVE!</h2><p style="margin:20px 0;font-size:18px"><a href="{url}" style="color:#38bdf8">{url}</a></p><a href="/" style="color:#94a3b8">Back</a></body></html>'

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=False)
PYEOF
```

---

## Part 10: Systemd Service

```bash
sudo tee /etc/systemd/system/hosting-dashboard.service << 'EOF'
[Unit]
Description=HostKube Dashboard
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/kind-hosting/k8s-hosting-platform/06-automation-scripts/
ExecStart=/usr/bin/python3 /home/ubuntu/kind-hosting/k8s-hosting-platform/06-automation-scripts/dashboard.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
