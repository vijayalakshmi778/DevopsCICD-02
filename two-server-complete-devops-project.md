# Complete Two-Server DevOps CI/CD Project
## From AWS EC2 creation to GitHub webhook, Jenkins, Docker Hub, Kubernetes, Prometheus and Grafana

**Project type:** Hands-on training lab  
**Operating system:** Ubuntu Server 24.04 LTS  
**Architecture:** Two separate AWS EC2 instances  
**Application:** A small Nginx-hosted web application with automated tests  
**Pipeline:** GitHub → Jenkins → Tests → Docker build → Docker Hub → Kubernetes deployment → Smoke test  
**Monitoring:** Prometheus + Grafana + Kubernetes metrics

---

# 0. Important architecture decision

You asked for a **two-server project**. Therefore, Kubernetes must run on a separate EC2 instance from Jenkins. Do **not** install K3s on the Jenkins EC2 in this design.

| Server | Suggested instance | RAM | Purpose |
|---|---|---:|---|
| Server 1 – `jenkins-server` | `t3.medium` | 4 GiB | Jenkins, Git, Docker CLI/engine, kubectl, Python |
| Server 2 – `k3s-server` | `t3.xlarge` | 16 GiB | K3s Kubernetes, application workloads, Prometheus, Grafana |

Suggested EBS: 30 GiB for Jenkins and 50 GiB for K3s. These are comfortable training-lab starting points, not mandatory minimums. Instance availability and cost vary by AWS region. Stop or delete lab resources when not in use.

## Architecture

```text
Developer (VS Code)
       |
       | git push
       v
     GitHub repository
       |
       | HTTPS webhook
       v
+--------------------------------------+
| Server 1: Jenkins EC2                |
| Ubuntu 24.04                         |
| Jenkins + Git + Docker + kubectl     |
| 1. Checkout source                   |
| 2. Run tests                         |
| 3. Build Docker image                |
| 4. Push image to Docker Hub          |
| 5. Deploy to Kubernetes over private |
|    VPC network                       |
+------------------+-------------------+
                   |
                   | Kubernetes API :6443
                   | private IP only
                   v
+--------------------------------------+
| Server 2: K3s EC2                    |
| Ubuntu 24.04 + K3s                   |
| Namespace: devops-demo               |
| Deployment + Service                 |
| Prometheus + Grafana                 |
+--------------------------------------+
       |
       +---- Application: NodePort 30080
       +---- Monitoring: SSH tunnel only
```

**Network rule:** Both EC2 instances should be in the same VPC. Prefer the same subnet/AZ for a simple lab. The Kubernetes API port `6443` must only accept traffic from the Jenkins EC2 security group. Do not expose the Kubernetes API to `0.0.0.0/0`.

---

# 1. Before starting

You need:

- An AWS account with permission to create EC2 instances, security groups and key pairs.
- A GitHub account.
- A Docker Hub account.
- VS Code installed on your computer.
- SSH client (Windows PowerShell includes OpenSSH on current Windows versions).

Create or identify:
- AWS region: choose one region and use it for both EC2 instances.
- SSH key pair: create one, for example `devops-training-key`.
- GitHub repository name: `jenkins-k8s-webhook-demo`.
- Docker Hub repository name: `jenkins-k8s-webhook-demo`.

Never paste private keys, passwords, Docker Hub tokens or Kubernetes tokens into GitHub.

---

# 2. Create the AWS network and security groups

## 2.1 Choose the VPC

In AWS Console:
1. Open **VPC**.
2. Use the default VPC for a short training lab, or create a dedicated VPC.
3. Ensure both EC2 instances will be launched into the same VPC.
4. Note the VPC ID and subnet ID.

A dedicated VPC is preferable for a repeatable classroom lab. The default VPC is acceptable if you understand that it may contain other resources.

## 2.2 Create the Jenkins security group

EC2 Console → Network & Security → Security Groups → Create security group.

Name: `sg-jenkins-training`

Inbound rules:

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | Your public IP `/32` | Admin access |
| Custom TCP | 8080 | Your public IP `/32` | Jenkins web UI |
| Custom TCP | 50000 | Do not add unless inbound agents are actually used | Not required for this project |

Do not open Jenkins port 8080 to the whole internet. For a classroom shared environment, use a VPN or a trusted office IP range.

Outbound: allow required outbound internet access. Jenkins needs GitHub, Docker Hub and Ubuntu package repositories.

## 2.3 Create the Kubernetes security group

Name: `sg-k3s-training`

Inbound rules:

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | Your public IP `/32` | Admin access |
| Custom TCP | 6443 | `sg-jenkins-training` | Jenkins to Kubernetes API |
| Custom TCP | 30080 | Your public IP `/32` | Demo application in browser |
| Custom TCP | 30080 | `sg-jenkins-training` | Jenkins post-deployment HTTP smoke test |
| Custom TCP | 30000-32767 | Do not open the full range | Only add a specific NodePort when needed |

K3s single-server uses a Kubernetes API on TCP 6443. The app in this guide uses NodePort 30080.

For Prometheus and Grafana, **do not add public inbound rules**. Use SSH port forwarding later.

## 2.4 K3s security group note

For a single-node K3s server, you do not need to open the Kubernetes node-to-node ports. If you later add K3s agents, configure the required node traffic using the official K3s networking documentation and restrict it to the cluster security group.

---

# 3. Create the two Ubuntu EC2 instances

Repeat the launch workflow twice.

## 3.1 Create Server 1 – Jenkins

EC2 → Instances → Launch instances.

Set:

- Name: `jenkins-server`
- AMI: Ubuntu Server 24.04 LTS (64-bit x86)
- Instance type: `t3.medium` or larger
- Key pair: `devops-training-key`
- VPC: the selected VPC
- Subnet: selected subnet
- Auto-assign public IP: Enable
- Security group: `sg-jenkins-training`
- Storage: 30 GiB gp3

Launch the instance.

Record:
- Jenkins public IPv4: `JENKINS_PUBLIC_IP`
- Jenkins private IPv4: `JENKINS_PRIVATE_IP`
- Instance ID

## 3.2 Create Server 2 – Kubernetes

Launch another instance.

Set:

- Name: `k3s-server`
- AMI: Ubuntu Server 24.04 LTS (64-bit x86)
- Instance type: `t3.xlarge` (4 vCPU, 16 GiB RAM) recommended for this combined Kubernetes + monitoring lab
- Same key pair
- Same VPC
- Prefer same subnet/AZ as Jenkins for a simple lab
- Auto-assign public IP: Enable
- Security group: `sg-k3s-training`
- Storage: 50 GiB gp3

Launch the instance.

Record:
- K3s public IPv4: `K3S_PUBLIC_IP`
- K3s private IPv4: `K3S_PRIVATE_IP`
- Instance ID

**Important:** Replace every placeholder such as `JENKINS_PUBLIC_IP` and `K3S_PRIVATE_IP` in commands with the actual address. Do not type the placeholder text literally.

---

# 4. Connect to both servers

On Windows, open PowerShell. Move to the folder containing your `.pem` key.

```powershell
cd $HOME\Downloads
ssh -i .\devops-training-key.pem ubuntu@JENKINS_PUBLIC_IP
```

For the Kubernetes EC2, open a second PowerShell window:

```powershell
cd $HOME\Downloads
ssh -i .\devops-training-key.pem ubuntu@K3S_PUBLIC_IP
```

If SSH says the key permissions are too open, use Windows file permissions to restrict access to your user account. Do not upload the `.pem` key anywhere.

On **both** Ubuntu servers:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl wget unzip git ca-certificates gnupg lsb-release \
  software-properties-common apt-transport-https jq
sudo reboot
```

Reconnect after reboot.

Verify:

```bash
lsb_release -a
free -h
df -h
```

Expected:
- Ubuntu 24.04 is shown.
- Memory and disk are visible.
- No package manager errors.

---

# 5. Install and configure K3s on Server 2

All commands in this section run on **Server 2 (`k3s-server`)**.

## 5.1 Install K3s

```bash
curl -sfL https://get.k3s.io | sh -
```

Check service:

```bash
sudo systemctl status k3s --no-pager
sudo k3s kubectl get nodes -o wide
```

Expected: one node with status `Ready`.

## 5.2 Configure kubectl for the Ubuntu user

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown "$USER":"$USER" ~/.kube/config
chmod 600 ~/.kube/config
```

Test:

```bash
kubectl get nodes
kubectl get pods -A
```

Expected: K3s system pods are running. Some pods may take a few minutes after installation.

## 5.3 Configure the API endpoint for Jenkins access

K3s kubeconfig initially points to `127.0.0.1`. Jenkins cannot use that address because Jenkins is on another server.

On Server 2, replace the server address with the K3s private IP in the user's kubeconfig:

```bash
K3S_PRIVATE_IP="REPLACE_WITH_K3S_PRIVATE_IP"
sed -i "s#https://127.0.0.1:6443#https://${K3S_PRIVATE_IP}:6443#g" ~/.kube/config
```

Check:

```bash
grep server ~/.kube/config
```

Expected:
```text
    server: https://YOUR_K3S_PRIVATE_IP:6443
```

This file contains cluster credentials. Do not commit it to GitHub.

## 5.4 Confirm K3s is listening

```bash
sudo ss -lntp | grep 6443
```

The K3s API should listen on the server. The security group restricts who can connect.

## 5.5 Confirm security group connectivity from Jenkins

On Server 1, run:

```bash
nc -vz K3S_PRIVATE_IP 6443
```

If `nc` is missing:

```bash
sudo apt install -y netcat-openbsd
```

Expected: connection succeeds. If it fails, check:
- Both EC2s are in the same VPC.
- K3s security group inbound TCP 6443 source is the Jenkins security group.
- K3s service is running.
- The private IP is correct.

---

# 6. Install Jenkins and Docker on Server 1

All commands in this section run on **Server 1 (`jenkins-server`)**.

## 6.1 Install Java

Jenkins requires a supported Java runtime. For this lab use Java 21:

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
java -version
```

## 6.2 Install Jenkins

Use the official Jenkins Debian/Ubuntu package repository instructions. The following is the current repository-key pattern; if Jenkins changes its repository instructions, follow the official Jenkins Linux installation page.

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/" | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
```

Retrieve the initial password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open in your browser:

```text
http://JENKINS_PUBLIC_IP:8080
```

Complete the setup:
1. Paste the initial administrator password.
2. Select **Install suggested plugins**.
3. Create an administrator user.
4. Confirm the Jenkins URL.
5. Save and finish.

Do not leave Jenkins publicly accessible without access controls. Keep port 8080 restricted to your IP or access it through an SSH tunnel/VPN.

## 6.3 Install Docker Engine

Install Docker Engine using Docker's official Ubuntu repository:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker version
```

For this **training lab only**, allow Jenkins to use Docker:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Docker group membership effectively grants root-level control of the host. This is a lab shortcut. In production, use isolated ephemeral build agents and a hardened image-building approach rather than giving a shared Jenkins controller unrestricted Docker access.

Verify Jenkins can use Docker:

```bash
sudo -u jenkins -H bash -lc 'id'
```

A newly started Jenkins process should have the `docker` group. If it does not, reboot or restart the service and verify again:

```bash
sudo systemctl restart jenkins
```

## 6.4 Install Git, Python and kubectl

```bash
sudo apt install -y git python3 python3-venv python3-pip
```

Install kubectl using the official Kubernetes package repository or the official binary instructions. Example using the stable release endpoint:

```bash
KUBECTL_VERSION="$(curl -L -s https://dl.k8s.io/release/stable.txt)"
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
kubectl version --client
```

Check tools:

```bash
git --version
docker --version
python3 --version
kubectl version --client
```

---

# 7. Create a restricted Kubernetes deployer identity

Do not copy the K3s administrator kubeconfig into Jenkins. Create a dedicated ServiceAccount with limited permissions.

Run this section on **Server 2 (`k3s-server`)**.

## 7.1 Create namespace and RBAC

```bash
kubectl create namespace devops-demo
```

Create `jenkins-rbac.yaml`:

```bash
cat > jenkins-rbac.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins-deployer
  namespace: devops-demo
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: jenkins-deployer
  namespace: devops-demo
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
- apiGroups: [""]
  resources: ["services", "pods", "events"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: jenkins-deployer
  namespace: devops-demo
subjects:
- kind: ServiceAccount
  name: jenkins-deployer
  namespace: devops-demo
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: jenkins-deployer
EOF

kubectl apply -f jenkins-rbac.yaml
```

## 7.2 Create a token for the training lab

```bash
kubectl -n devops-demo create token jenkins-deployer --duration=24h
```

Copy the output securely. This token expires after 24 hours; create a new token and update the Jenkins credential when it expires.

Get the K3s CA certificate:

```bash
sudo cp /var/lib/rancher/k3s/server/tls/server-ca.crt /tmp/k3s-server-ca.crt
sudo chown "$USER":"$USER" /tmp/k3s-server-ca.crt
```

Copy the CA certificate to your local machine securely using SCP from your local PowerShell:

```powershell
scp -i .\devops-training-key.pem ubuntu@K3S_PUBLIC_IP:/tmp/k3s-server-ca.crt .\k3s-server-ca.crt
```

Do not upload the private CA key. The file above is the public CA certificate.

## 7.3 Test permissions

On Server 2:

```bash
kubectl auth can-i create deployments \
  --as=system:serviceaccount:devops-demo:jenkins-deployer -n devops-demo
kubectl auth can-i get pods \
  --as=system:serviceaccount:devops-demo:jenkins-deployer -n devops-demo
kubectl auth can-i get nodes \
  --as=system:serviceaccount:devops-demo:jenkins-deployer
```

Expected:
- create deployments: `yes`
- get pods: `yes`
- get nodes: `no`

The last result confirms the account is not a cluster administrator.

## 7.4 Add Kubernetes credentials to Jenkins

In Jenkins:
1. Manage Jenkins → Credentials.
2. Select the global domain.
3. Add Credentials.
4. Kind: **Secret text**.
5. Secret: paste the 24-hour ServiceAccount token.
6. ID: `k3s-deployer-token`.
7. Description: `K3s namespace deployer token`.
8. Save.

Add the CA certificate as a second credential:
1. Add Credentials.
2. Kind: **Secret file**.
3. Upload `k3s-server-ca.crt`.
4. ID: `k3s-server-ca`.
5. Save.

The Jenkins pipeline will build a temporary kubeconfig from these credentials.

---

# 8. Create the application project in VS Code

On your Windows computer:
1. Create a folder named `jenkins-k8s-webhook-demo`.
2. Open VS Code.
3. File → Open Folder → select that folder.
4. Create the files exactly as shown below.

Project structure:

```text
jenkins-k8s-webhook-demo/
├── app/
│   ├── index.html
│   └── style.css
├── tests/
│   └── test_site.py
├── k8s/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   └── service.yaml
├── .dockerignore
├── .gitignore
├── Dockerfile
├── Jenkinsfile
└── requirements-test.txt
```

## 8.1 `app/index.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Zetlan DevOps CI/CD Demo</title>
  <link rel="stylesheet" href="/style.css">
</head>
<body>
  <main class="container">
    <section class="card">
      <p class="eyebrow">AUTOMATED DELIVERY</p>
      <h1>Zetlan DevOps Demo</h1>
      <p class="intro">
        This application is delivered using GitHub, Jenkins, Docker and Kubernetes.
      </p>
      <div class="status">
        <span class="dot"></span>
        Application is running
      </div>
      <button id="checkButton" type="button">Run browser check</button>
      <p id="result" role="status">Waiting for your check.</p>
      <footer>Built for hands-on DevOps training</footer>
    </section>
  </main>
  <script>
    document.getElementById("checkButton").addEventListener("click", () => {
      document.getElementById("result").textContent =
        "Success: the application is responding in your browser.";
    });
  </script>
</body>
</html>
```

## 8.2 `app/style.css`

```css
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  font-family: Arial, Helvetica, sans-serif;
  color: #172033;
  background: #f3f6fb;
  display: grid;
  place-items: center;
}

.container {
  width: min(92%, 720px);
  padding: 24px;
}

.card {
  background: #fff;
  border: 1px solid #e1e7f0;
  border-radius: 18px;
  padding: clamp(24px, 5vw, 48px);
  box-shadow: 0 16px 40px rgba(20, 35, 60, .08);
}

.eyebrow {
  color: #2457c5;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

h1 {
  margin: 12px 0;
  font-size: clamp(30px, 6vw, 46px);
}

.intro {
  color: #526078;
  line-height: 1.7;
}

.status {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin: 20px 0;
  padding: 10px 14px;
  border-radius: 30px;
  background: #eaf8ef;
  color: #176b37;
}

.dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: #20a354;
}

button {
  display: block;
  border: 0;
  border-radius: 8px;
  padding: 12px 18px;
  background: #2457c5;
  color: white;
  font-weight: 700;
  cursor: pointer;
}

button:hover { background: #19449e; }

#result {
  min-height: 24px;
  color: #2457c5;
}

footer {
  margin-top: 30px;
  color: #7a8497;
  font-size: 13px;
}

@media (max-width: 480px) {
  .container { padding: 12px; }
  .card { border-radius: 12px; }
}
```

## 8.3 `Dockerfile`

```dockerfile
FROM nginx:1.27-alpine

COPY app/ /usr/share/nginx/html/

RUN printf '%s\n' \
  'server {' \
  '  listen 80;' \
  '  server_name _;' \
  '  root /usr/share/nginx/html;' \
  '  index index.html;' \
  '  location / { try_files $uri $uri/ =404; }' \
  '  location = /healthz { access_log off; return 200 "ok\n"; add_header Content-Type text/plain; }' \
  '}' > /etc/nginx/conf.d/default.conf

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1/healthz || exit 1
```

## 8.4 `.dockerignore`

```text
.git
.github
.venv
__pycache__
.pytest_cache
*.pyc
tests
```

## 8.5 `.gitignore`

```text
.venv/
__pycache__/
.pytest_cache/
*.pyc
.env
*.pem
kubeconfig
```

## 8.6 `requirements-test.txt`

```text
pytest==8.3.5
requests==2.32.3
```

## 8.7 `tests/test_site.py`

```python
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
HTML = (ROOT / "app" / "index.html").read_text(encoding="utf-8")
CSS = (ROOT / "app" / "style.css").read_text(encoding="utf-8")
DOCKERFILE = (ROOT / "Dockerfile").read_text(encoding="utf-8")


def test_page_title_and_heading_exist():
    assert "<title>Zetlan DevOps CI/CD Demo</title>" in HTML
    assert "<h1>Zetlan DevOps Demo</h1>" in HTML


def test_application_description_exists():
    assert "delivered using GitHub, Jenkins, Docker and Kubernetes" in HTML


def test_browser_check_button_exists():
    assert 'id="checkButton"' in HTML
    assert "application is responding" in HTML


def test_responsive_css_exists():
    assert "@media (max-width: 480px)" in CSS


def test_container_healthcheck_exists():
    assert "HEALTHCHECK" in DOCKERFILE
    assert "/healthz" in DOCKERFILE
```

## 8.8 `k8s/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: devops-demo
```

## 8.9 `k8s/deployment.yaml`

Replace `DOCKERHUB_USERNAME` with your actual Docker Hub username before committing.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: devops-demo
  labels:
    app: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: webapp
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: webapp
          image: DOCKERHUB_USERNAME/jenkins-k8s-webhook-demo:latest
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 80
          readinessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
```

## 8.10 `k8s/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp
  namespace: devops-demo
spec:
  type: NodePort
  selector:
    app: webapp
  ports:
    - name: http
      port: 80
      targetPort: 80
      nodePort: 30080
```

## 8.11 `Jenkinsfile`

Replace `DOCKERHUB_USERNAME` in the image name with your Docker Hub username. Jenkins credential IDs must match the IDs created later.

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = "DOCKERHUB_USERNAME/jenkins-k8s-webhook-demo"
        K8S_NAMESPACE = "devops-demo"
        K3S_API = "https://K3S_PRIVATE_IP:6443"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Tests') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements-test.txt
                    pytest -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                          --username "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${IMAGE_NAME}:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    string(credentialsId: 'k3s-deployer-token', variable: 'K8S_TOKEN'),
                    file(credentialsId: 'k3s-server-ca', variable: 'K8S_CA_FILE')
                ]) {
                    sh '''
                        set -eu
                        KUBECONFIG_FILE="$(mktemp)"
                        trap 'rm -f "$KUBECONFIG_FILE"' EXIT

                        CA_DATA="$(base64 -w 0 "$K8S_CA_FILE")"

                        cat > "$KUBECONFIG_FILE" <<EOF
apiVersion: v1
kind: Config
clusters:
- name: training-k3s
  cluster:
    certificate-authority-data: ${CA_DATA}
    server: ${K3S_API}
users:
- name: jenkins-deployer
  user:
    token: ${K8S_TOKEN}
contexts:
- name: training
  context:
    cluster: training-k3s
    user: jenkins-deployer
    namespace: ${K8S_NAMESPACE}
current-context: training
EOF
                        export KUBECONFIG="$KUBECONFIG_FILE"

                        # The namespace and deployer RBAC are created by the administrator beforehand.
                        kubectl apply -f k8s/service.yaml
                        kubectl apply -f k8s/deployment.yaml
                        kubectl set image deployment/webapp \
                          webapp=${IMAGE_NAME}:${BUILD_NUMBER} \
                          -n ${K8S_NAMESPACE}
                        kubectl rollout status deployment/webapp \
                          -n ${K8S_NAMESPACE} --timeout=180s
                        kubectl get pods -n ${K8S_NAMESPACE} -o wide
                    '''
                }
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    set -eu
                    for attempt in $(seq 1 12); do
                      if curl --fail --silent --show-error \
                        http://K3S_PRIVATE_IP:30080/healthz; then
                        echo "Application health check passed."
                        exit 0
                      fi
                      echo "Waiting for application endpoint (attempt ${attempt}/12)..."
                      sleep 5
                    done
                    echo "Application health check failed."
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Review the failed stage and console output.'
        }
        always {
            sh 'docker logout || true'
        }
    }
}
```

**Important:** The smoke test uses the K3s private IP. The K3s security group must allow TCP 30080 from the Jenkins security group as well as from your own public IP. This keeps the application endpoint private to the VPC and available to your browser only from the allowed IP.

---

# 9. Run the application locally and test Docker

Open the VS Code integrated terminal in the project root.

## 9.1 Run tests locally

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements-test.txt
pytest -v
```

If PowerShell blocks activation, use:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Expected: all five tests pass.

## 9.2 Build Docker image locally

Install Docker Desktop first if you want to run Docker locally. Otherwise, perform the image build in Jenkins.

```bash
docker build -t jenkins-k8s-webhook-demo:local .
docker run -d --name devops-demo-local -p 8081:80 jenkins-k8s-webhook-demo:local
```

Open:

```text
http://localhost:8081
```

Test health:

```bash
curl http://localhost:8081/healthz
```

Expected response:

```text
ok
```

Stop and remove the local container:

```bash
docker rm -f devops-demo-local
```

---

# 10. Create GitHub repository and push source code

On GitHub:
1. Create a new repository: `jenkins-k8s-webhook-demo`.
2. Set it to Private or Public according to your training needs.
3. Do not initialize with README if you already have local files.
4. Copy the HTTPS repository URL.

Before pushing:
- Replace `DOCKERHUB_USERNAME` in `k8s/deployment.yaml`.
- Replace `DOCKERHUB_USERNAME` in `Jenkinsfile`.
- Replace `K3S_PRIVATE_IP` in `Jenkinsfile`.
- Ensure no tokens, passwords, `.pem` files or kubeconfig files are in the project.

In VS Code terminal:

```bash
git init
git branch -M main
git add .
git status
git commit -m "Initial DevOps CI/CD project"
git remote add origin https://github.com/GITHUB_USERNAME/jenkins-k8s-webhook-demo.git
git push -u origin main
```

Replace `GITHUB_USERNAME` with your GitHub username.

If Git asks for credentials over HTTPS, use GitHub's supported authentication flow or a Personal Access Token. Do not use your account password as a Git password.

Verify all project files appear in the GitHub repository.

---

# 11. Create Docker Hub repository and Jenkins credentials

## 11.1 Docker Hub

1. Sign in to Docker Hub.
2. Create repository: `jenkins-k8s-webhook-demo`.
3. Choose Public for the simplest training lab, or Private if you also configure Kubernetes image-pull credentials.
4. Create a Docker Hub Personal Access Token (PAT) with the minimum permissions required to push images.
5. Copy the token once and store it securely.

For a **private** Docker Hub repository, Kubernetes must also receive an image pull secret in the `devops-demo` namespace. This guide's simplest path assumes a public repository.

## 11.2 Add Docker Hub credential to Jenkins

Jenkins → Manage Jenkins → Credentials → global → Add Credentials.

- Kind: Username with password
- Username: Docker Hub username
- Password: Docker Hub PAT (not your account password)
- ID: `dockerhub-credentials`
- Description: Docker Hub push credential

Save.

---

# 12. Configure Jenkins pipeline

## 12.1 Install required plugins

Jenkins → Manage Jenkins → Plugins → Available plugins.

Ensure these are installed:
- Pipeline
- Git
- GitHub
- Credentials Binding
- SSH Build Agents only if you later use agents

Install and restart Jenkins if requested.

## 12.2 Create a Pipeline job

1. Jenkins dashboard → New Item.
2. Name: `jenkins-k8s-webhook-demo`.
3. Select **Pipeline**.
4. Click OK.
5. Under Build Triggers, select **GitHub hook trigger for GITScm polling**.
6. Under Pipeline:
   - Definition: Pipeline script from SCM
   - SCM: Git
   - Repository URL: your GitHub repository HTTPS URL
   - Credentials: add GitHub credentials if repository is private
   - Branch Specifier: `*/main`
   - Script Path: `Jenkinsfile`
7. Save.

## 12.3 Run the first build manually

Click **Build Now**.

Open the build → Console Output.

Expected stages:
1. Checkout
2. Unit Tests
3. Build Docker Image
4. Push to Docker Hub
5. Deploy to Kubernetes
6. Smoke Test

If it fails, troubleshoot the failed stage before proceeding. Do not continue to webhook configuration until a manual build succeeds.

---

# 13. Configure GitHub webhook

In GitHub repository:
1. Settings → Webhooks → Add webhook.
2. Payload URL:

```text
http://JENKINS_PUBLIC_IP:8080/github-webhook/
```

3. Content type: `application/json`
4. Secret: optional but recommended; if using a secret, configure matching Jenkins/GitHub webhook secret handling.
5. Select **Just the push event**.
6. Add webhook.

In Jenkins, confirm the job has **GitHub hook trigger for GITScm polling** enabled.

Push a change:

```bash
git add .
git commit -m "Trigger automated pipeline"
git push origin main
```

Expected:
- GitHub webhook delivery is successful.
- Jenkins automatically starts a new build.

**Security note:** A public Jenkins endpoint is not ideal. For a real environment, use HTTPS behind a reverse proxy, authentication, network allowlists or a private connectivity approach. Never expose Jenkins administration to the whole internet for convenience.

---

# 14. Verify Kubernetes deployment

Run these commands on **Server 2 (`k3s-server`)**:

```bash
kubectl get namespaces
kubectl get deployments -n devops-demo
kubectl get pods -n devops-demo -o wide
kubectl get services -n devops-demo
kubectl describe deployment webapp -n devops-demo
```

Expected:
- Namespace `devops-demo` exists.
- Deployment `webapp` is available.
- Two replicas are running.
- Service `webapp` has NodePort `30080`.

Open:

```text
http://K3S_PUBLIC_IP:30080
```

Health endpoint:

```bash
curl http://K3S_PUBLIC_IP:30080/healthz
```

Expected:

```text
ok
```

If the page does not open:
- Check the K3s security group allows TCP 30080 from your public IP.
- Check `kubectl get pods -n devops-demo`.
- Check `kubectl describe pod POD_NAME -n devops-demo`.
- Check `kubectl logs POD_NAME -n devops-demo`.
- Check the Service selector matches pod labels.

---

# 15. Kubernetes practical exercises

Run on Server 2.

## 15.1 Inspect resources

```bash
kubectl get all -n devops-demo
kubectl get pods -o wide -n devops-demo
kubectl describe pod POD_NAME -n devops-demo
kubectl get events -n devops-demo --sort-by=.metadata.creationTimestamp
```

## 15.2 Scale from two to four replicas

```bash
kubectl scale deployment webapp --replicas=4 -n devops-demo
kubectl get pods -w -n devops-demo
```

Return to two:

```bash
kubectl scale deployment webapp --replicas=2 -n devops-demo
```

## 15.3 Test self-healing

Get pod names:

```bash
kubectl get pods -n devops-demo
```

Delete one pod:

```bash
kubectl delete pod POD_NAME -n devops-demo
```

Watch Kubernetes create a replacement:

```bash
kubectl get pods -w -n devops-demo
```

Explain: the Deployment's ReplicaSet controller maintains the desired replica count.

## 15.4 Rolling update

Change the application text in `app/index.html`, commit and push. Jenkins should build a new image and deploy it with a build-number tag.

Watch rollout:

```bash
kubectl rollout status deployment/webapp -n devops-demo
kubectl rollout history deployment/webapp -n devops-demo
```

## 15.5 Rollback

```bash
kubectl rollout undo deployment/webapp -n devops-demo
kubectl rollout status deployment/webapp -n devops-demo
kubectl rollout history deployment/webapp -n devops-demo
```

Note: A subsequent Jenkins deployment may replace the rollback with the latest pipeline image. Explain the difference between a manual rollback and reverting source code through Git.

## 15.6 Troubleshoot a failing pod

```bash
kubectl get pods -n devops-demo
kubectl describe pod POD_NAME -n devops-demo
kubectl logs POD_NAME -n devops-demo
kubectl get events -n devops-demo --sort-by=.metadata.creationTimestamp
```

Common statuses:
- `ImagePullBackOff`: wrong image name, tag, private registry or pull secret.
- `CrashLoopBackOff`: container process repeatedly exits; inspect logs.
- `Pending`: resource shortage, scheduling or storage issue.
- `Running` but not `Ready`: readiness probe or app endpoint issue.

---

# 16. Install Prometheus and Grafana on Server 2

This lab uses the Prometheus community `kube-prometheus-stack` Helm chart. It installs Prometheus, Grafana, Alertmanager and Kubernetes monitoring components.

## 16.1 Install Helm

On Server 2:

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

For repeatable production use, pin and verify a specific Helm release instead of relying on an unpinned install script.

## 16.2 Add Prometheus community chart repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

## 16.3 Create monitoring namespace

```bash
kubectl create namespace monitoring
```

## 16.4 Install the monitoring stack

Set a strong Grafana password:

```bash
GRAFANA_PASSWORD='REPLACE_WITH_A_STRONG_PASSWORD'
```

Install:

```bash
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword="$GRAFANA_PASSWORD" \
  --set prometheus.prometheusSpec.retention=3d
```

Wait for pods:

```bash
kubectl get pods -n monitoring -w
```

It can take several minutes. Check:

```bash
kubectl get pods -n monitoring
kubectl get services -n monitoring
```

Do not publish Grafana or Prometheus ports to the public internet.

## 16.5 Access Grafana using SSH tunnel

On Server 2, start port forwarding:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 --address 127.0.0.1
```

Keep this terminal open.

On your Windows computer, open a new PowerShell:

```powershell
ssh -i .\devops-training-key.pem -L 3000:127.0.0.1:3000 ubuntu@K3S_PUBLIC_IP
```

Open in browser:

```text
http://localhost:3000
```

Login:
- Username: `admin`
- Password: the Grafana password you set above.

## 16.6 Access Prometheus using SSH tunnel

On Server 2, in another terminal:

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 --address 127.0.0.1
```

On Windows PowerShell:

```powershell
ssh -i .\devops-training-key.pem -L 9090:127.0.0.1:9090 ubuntu@K3S_PUBLIC_IP
```

Open:

```text
http://localhost:9090
```

If the Service name differs, discover it:

```bash
kubectl get svc -n monitoring
```

## 16.7 Explore dashboards and metrics

Grafana → Dashboards. Explore the Kubernetes dashboards installed by the chart.

Prometheus → Graph. Try these queries:

```promql
up
```

```promql
kube_pod_info
```

```promql
container_memory_working_set_bytes
```

```promql
rate(container_cpu_usage_seconds_total[5m])
```

These show target availability, pod information, memory usage and CPU usage. Metric availability can vary with chart versions and enabled components.

## 16.8 Monitor the demo application

The base project exposes the app through Nginx but does not yet deploy an application-specific metrics exporter. Kubernetes cluster and container metrics are available from the monitoring stack. For application request metrics, add an Nginx exporter and a ServiceMonitor as a separate extension after the base stack is working.

---

# 17. End-to-end version update exercise

This exercise proves the full CI/CD workflow.

1. Open `app/index.html` in VS Code.
2. Change the heading or add a version label, for example `Release 2`.
3. Save the file.
4. Run local tests.
5. Commit and push.

```bash
pytest -v
git add .
git commit -m "Release version 2"
git push origin main
```

Observe:
- GitHub receives the push.
- Webhook triggers Jenkins.
- Jenkins checks out the new source.
- Tests run.
- Docker image is built with a new build number.
- Image is pushed to Docker Hub.
- Jenkins updates the Kubernetes Deployment.
- Kubernetes completes a rolling update.
- The updated page appears at `http://K3S_PUBLIC_IP:30080`.

Check:

```bash
kubectl rollout status deployment/webapp -n devops-demo
kubectl get pods -n devops-demo
kubectl describe deployment webapp -n devops-demo
```

---

# 18. Prove the test gate works

This is an important DevOps lesson: a failed test must stop the pipeline before image push and deployment.

1. Temporarily edit a test in `tests/test_site.py` so an assertion is intentionally false.
2. Commit and push.
3. Observe Jenkins fail at **Unit Tests**.
4. Confirm Docker build, Docker push and Kubernetes deployment stages did not run.
5. Restore the test.
6. Commit and push the fix.
7. Confirm the pipeline succeeds again.

Do not leave intentionally failing code in the main branch.

---

# 19. Troubleshooting guide

| Problem | Checks / solution |
|---|---|
| Cannot SSH | Check public IP, key pair, username `ubuntu`, route table and SSH source IP rule. |
| Jenkins page unavailable | `sudo systemctl status jenkins`; `sudo journalctl -u jenkins -n 100 --no-pager`; check port 8080 security group. |
| Jenkins cannot run Docker | `sudo -u jenkins -H bash -lc 'docker ps'`; verify Docker service and Jenkins group membership; restart Jenkins. |
| Docker login fails | Use Docker Hub username and PAT; verify credential ID `dockerhub-credentials`. |
| Jenkins cannot reach K3s | Test `nc -vz K3S_PRIVATE_IP 6443`; check same VPC and security group source. |
| `x509` certificate error | Confirm CA certificate is from the K3s server and Jenkinsfile API address is the K3s private IP. |
| `Unauthorized` | Token may be expired or wrong; create a new ServiceAccount token and update Jenkins secret text credential. |
| `Forbidden` | Check ServiceAccount namespace, Role, RoleBinding and required verbs. |
| `ImagePullBackOff` | Check Docker Hub image path/tag and repository visibility. For private repo configure `imagePullSecret`. |
| Pod not ready | `kubectl describe pod`; `kubectl logs`; check `/healthz` probe and container port. |
| App URL times out | Check NodePort 30080 security group and `kubectl get svc,pods -n devops-demo`. |
| Grafana port-forward fails | `kubectl get svc -n monitoring`; check Grafana pod readiness and use the actual service name. |
| No metrics | Wait for monitoring pods; check Prometheus targets and chart configuration. |

Useful logs:

```bash
# Jenkins server
sudo journalctl -u jenkins -f
sudo journalctl -u docker -f

# K3s server
sudo journalctl -u k3s -f
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

---

# 20. Security and production notes

This is a training lab, not a production reference architecture.

- Restrict SSH and Jenkins web access to trusted IPs or VPN.
- Never expose Kubernetes API port 6443 publicly.
- Never commit tokens, kubeconfigs, private keys or passwords.
- Use short-lived Kubernetes tokens and rotate them.
- Keep Kubernetes RBAC limited to the application namespace.
- Docker group access on the Jenkins host is effectively root; use isolated build agents in production.
- Use HTTPS for Jenkins and webhook delivery in a real deployment.
- Use private image repositories and Kubernetes image pull secrets where required.
- A single K3s server is not highly available.
- Back up Jenkins configuration, credentials and Kubernetes manifests securely.
- Pin container image and Helm chart versions for repeatability.
- Review AWS costs and stop or terminate resources when the lab is finished.

---

# 21. Cleanup – avoid ongoing AWS charges

When the training is complete:

1. Save the GitHub repository and any required project notes.
2. Export or back up Jenkins configuration if needed.
3. Remove the Kubernetes resources if you want to keep the EC2 but clean the cluster:

```bash
helm uninstall monitoring -n monitoring
kubectl delete namespace devops-demo
```

4. If the lab is finished, terminate both EC2 instances.
5. Delete unused EBS volumes, snapshots, Elastic IPs and other billable resources.
6. Delete unused security groups and key pairs only after confirming they are not used elsewhere.

Stopping an EC2 instance may stop compute charges, but EBS storage and some other resources can continue to incur charges. Terminate only after backing up anything you need.

---

# 22. Student practical assessment checklist

The student should demonstrate each item without copying the instructor's commands blindly.

- [ ] Create two Ubuntu EC2 instances in the same VPC.
- [ ] Configure security groups with restricted inbound access.
- [ ] Install Jenkins and Docker on Server 1.
- [ ] Install K3s on Server 2.
- [ ] Explain private IP versus public IP.
- [ ] Explain why Jenkins connects to Kubernetes through private IP.
- [ ] Create and run the application tests.
- [ ] Build and run a Docker image.
- [ ] Push source code to GitHub.
- [ ] Configure Docker Hub credentials in Jenkins.
- [ ] Configure Kubernetes ServiceAccount and namespace-scoped RBAC.
- [ ] Configure Jenkins pipeline from SCM.
- [ ] Configure GitHub webhook and demonstrate automatic build.
- [ ] Deploy the app to Kubernetes.
- [ ] Scale replicas up and down.
- [ ] Delete a pod and demonstrate self-healing.
- [ ] Perform a rolling update and rollback.
- [ ] Explain and troubleshoot `ImagePullBackOff` and `CrashLoopBackOff`.
- [ ] Install Prometheus and Grafana.
- [ ] Access monitoring tools using SSH tunnels.
- [ ] Demonstrate a failed test stopping the pipeline.
- [ ] Explain lab security limitations and production improvements.

---

# 23. Official documentation

Use official documentation to verify current installation commands and supported versions:

- AWS EC2: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html
- Ubuntu Server: https://ubuntu.com/server/docs
- Jenkins on Linux: https://www.jenkins.io/doc/book/installing/linux/
- Docker Engine on Ubuntu: https://docs.docker.com/engine/install/ubuntu/
- Kubernetes kubectl: https://kubernetes.io/docs/tasks/tools/
- K3s: https://docs.k3s.io/
- Kubernetes Deployments: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- Kubernetes RBAC: https://kubernetes.io/docs/reference/access-authn-authz/rbac/
- Helm: https://helm.sh/docs/intro/install/
- Prometheus community Helm charts: https://github.com/prometheus-community/helm-charts
- Grafana: https://grafana.com/docs/grafana/latest/
- GitHub webhooks: https://docs.github.com/en/webhooks
- Docker Hub: https://docs.docker.com/docker-hub/

---

## Final completion definition

The project is complete when a source-code change pushed to GitHub automatically triggers Jenkins, passes tests, creates and pushes a versioned Docker image, deploys that image to the separate K3s server, and the updated application is reachable through the NodePort. Prometheus and Grafana must be accessible securely through SSH tunnels and show Kubernetes monitoring data.
