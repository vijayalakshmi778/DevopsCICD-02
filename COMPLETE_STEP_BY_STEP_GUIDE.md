# Complete DevOps CI/CD Project: GitHub → Jenkins → Docker Hub → Kubernetes → Monitoring

This project extends the supplied Jenkins/GitHub/Docker/AWS EC2 lab. It keeps the existing Jenkins server and uses a **separate new AWS EC2 instance as a single-node K3s Kubernetes cluster**.

## Final architecture

```text
Developer / VS Code
  | git push
  v
GitHub repository (main)
  | GitHub webhook
  v
Existing Jenkins server
  | checkout → tests → docker build → push image
  | kubectl deploy through restricted kubeconfig
  v
Docker Hub registry  --------------------+
                                         |
New AWS EC2: K3s Kubernetes cluster <---+
  | Namespace: devops-demo
  | Deployment: 2 replicas
  | Service: NodePort 30080
  | Nginx + Nginx Prometheus Exporter
  v
Live application: http://K3S_PUBLIC_IP:30080

Kubernetes metrics + application metrics
  v
Prometheus → Grafana
```

## What is in this project?

- `index.html`, `style.css`, `nginx.conf`: static website served by Nginx.
- `tests/test_site.py`: automated tests.
- `Dockerfile`: container image definition.
- `Jenkinsfile`: checkout → tests → build → push → Kubernetes deploy → smoke verification.
- `k8s/`: Namespace, Deployment, NodePort Service, ServiceMonitor and Jenkins RBAC.
- `scripts/create-jenkins-kubeconfig.sh`: creates a namespace-scoped Jenkins identity and kubeconfig.

---

# PART A — Understand the two-server design

| Server | Purpose | Installed software |
|---|---|---|
| Existing Jenkins EC2 | CI/CD controller and build executor | Jenkins, Git, Docker CLI/Engine, kubectl |
| New deployment EC2 | Runs the application | Ubuntu, K3s Kubernetes, Helm |

Do not install another Jenkins controller on the new deployment EC2. The Jenkins server reaches the Kubernetes API on the deployment EC2 over the private VPC network.

## Recommended lab sizing

- Jenkins EC2: existing server; ensure enough free RAM/disk for Docker builds.
- Kubernetes EC2: 4 vCPU, 8 GiB RAM, 50 GiB EBS recommended for app + Prometheus/Grafana lab.
- Both instances should be in the same AWS VPC and preferably the same region.
- This is a single-node Kubernetes training cluster, not production high availability.

## Security group rules

### New Kubernetes EC2 inbound

| Port | Source | Purpose |
|---|---|---|
| 22 | Your public IP | SSH administration |
| 30080 | Your public IP or approved student CIDR | Application NodePort |
| 6443 | Jenkins EC2 security group only | Kubernetes API for Jenkins |
| 10250 | Do not open publicly | Kubelet; keep private |

Do not expose port 6443 to `0.0.0.0/0`. Do not expose Grafana/Prometheus publicly; use SSH port forwarding.

### Jenkins EC2 inbound

- 22: your IP only.
- 8080/HTTPS endpoint: only as required for Jenkins administration and GitHub webhook delivery.
- Secure Jenkins with HTTPS, authentication and current updates. GitHub must be able to reach the webhook endpoint.

### Outbound

Both EC2 instances need outbound internet access for package installation, GitHub and Docker Hub. Jenkins needs private network access to the Kubernetes EC2 private IP on TCP 6443.

---

# PART B — Create the Kubernetes deployment EC2

## Step 1. Launch EC2

AWS Console → EC2 → Launch instance.

1. Name: `k3s-deployment-server`
2. AMI: Ubuntu Server 24.04 LTS.
3. Instance type: recommended 4 vCPU / 8 GiB for this all-in-one monitoring lab.
4. Select an SSH key pair.
5. Choose the same VPC as Jenkins.
6. Create/attach the security group described above.
7. EBS: 50 GiB recommended.
8. Launch and wait for status checks to pass.

Record:
- Public IPv4: `K3S_PUBLIC_IP`
- Private IPv4: `K3S_PRIVATE_IP`
- Jenkins private IPv4: `JENKINS_PRIVATE_IP`

Use the actual values from your AWS console.

## Step 2. Connect to the new EC2

From Windows PowerShell:

```powershell
ssh -i "$env:USERPROFILE\Downloads\your-key.pem" ubuntu@K3S_PUBLIC_IP
```

Replace the IP and key filename.

Check:

```bash
whoami
hostname
cat /etc/os-release
free -h
df -h
```

Update Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl wget git ca-certificates gnupg jq
```

## Step 3. Install K3s

Run on the **new Kubernetes EC2**:

```bash
curl -sfL https://get.k3s.io | sh -
```

Enable and check:

```bash
sudo systemctl enable --now k3s
sudo systemctl status k3s --no-pager
sudo kubectl get nodes -o wide
sudo kubectl get pods -A
```

K3s installs Kubernetes and a container runtime (containerd). Docker is not required on the Kubernetes node.

Set up kubectl for the ubuntu user:

```bash
mkdir -p "$HOME/.kube"
sudo cp /etc/rancher/k3s/k3s.yaml "$HOME/.kube/config"
sudo chown "$USER:$USER" "$HOME/.kube/config"
chmod 600 "$HOME/.kube/config"
```

Verify:

```bash
kubectl get nodes
kubectl get pods -A
kubectl get storageclass
```

Expected: the node becomes `Ready`.

**Security:** Never make `/etc/rancher/k3s/k3s.yaml` world-readable. The admin kubeconfig grants broad cluster access. Keep it on the administrator account only.

## Step 4. Check Kubernetes API binding

```bash
sudo ss -lntp | grep 6443
```

K3s normally listens on TCP 6443. The Jenkins server must reach `K3S_PRIVATE_IP:6443` through the VPC and security group.

From Jenkins EC2 later, test:

```bash
nc -vz K3S_PRIVATE_IP 6443
```

If `nc` is missing on Jenkins:

```bash
sudo apt install -y netcat-openbsd
```

Do not open 6443 to the public internet.

---

# PART C — Install tools on the existing Jenkins server

## Step 5. Check existing Jenkins server

SSH to the existing Jenkins EC2:

```bash
ssh -i "your-jenkins-key.pem" ubuntu@JENKINS_PUBLIC_IP
```

Check:

```bash
sudo systemctl status jenkins --no-pager
git --version
docker --version
docker buildx version
ssh -V
```

Jenkins itself must be able to run Docker commands:

```bash
sudo -u jenkins docker version
```

If Docker is not installed, install Docker Engine using the official Ubuntu guide:
https://docs.docker.com/engine/install/ubuntu/

For this isolated lab only, you may add the Jenkins service user to the Docker group:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Then test again:

```bash
sudo -u jenkins docker version
```

**Security warning:** Docker group membership is effectively root-level access to the host. Use a dedicated lab server/agent. Production Jenkins controllers should not receive unrestricted Docker socket access.

Install Git, Python, venv and kubectl if missing:

```bash
sudo apt update
sudo apt install -y git python3 python3-venv python3-pip curl ca-certificates
```

Install kubectl using the official Kubernetes installation instructions:
https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

Verify:

```bash
kubectl version --client
```

The Jenkins service account needs these executables on its PATH:

```bash
sudo -u jenkins which git
sudo -u jenkins which docker
sudo -u jenkins which kubectl
sudo -u jenkins which python3
```

If a command is not found, install it or configure the Jenkins agent PATH.

---

# PART D — Create Kubernetes RBAC for Jenkins

## Step 6. Transfer the project folder to the Kubernetes EC2

You can create the GitHub repository first and clone it to the K3s server, or copy the project folder to it. For the first setup, copy the extracted project folder to the K3s server using SCP.

From Windows PowerShell, from the directory containing the extracted project:

```powershell
scp -i "$env:USERPROFILE\Downloads\your-key.pem" -r .\jenkins-k8s-webhook-demo ubuntu@K3S_PUBLIC_IP:/home/ubuntu/
```

SSH to the K3s EC2 and enter the project:

```bash
cd ~/jenkins-k8s-webhook-demo
```

Apply namespace and RBAC:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/jenkins-rbac.yaml
```

Inspect:

```bash
kubectl get namespace devops-demo
kubectl get serviceaccount,role,rolebinding -n devops-demo
```

The Jenkins service account can manage only the resources needed in the `devops-demo` namespace. It cannot list cluster nodes or administer the whole cluster.

## Step 7. Create a restricted kubeconfig for Jenkins

The helper script creates a Kubernetes service-account token Secret for this lab. This is a long-lived token; protect it and revoke it after training. Production should use short-lived credentials or an external identity mechanism.

Run on the K3s EC2:

```bash
chmod +x scripts/create-jenkins-kubeconfig.sh
./scripts/create-jenkins-kubeconfig.sh K3S_PRIVATE_IP /home/ubuntu/jenkins-kubeconfig.yaml
```

Test it:

```bash
KUBECONFIG=/home/ubuntu/jenkins-kubeconfig.yaml kubectl get deployments -n devops-demo
KUBECONFIG=/home/ubuntu/jenkins-kubeconfig.yaml kubectl auth can-i create deployments -n devops-demo
KUBECONFIG=/home/ubuntu/jenkins-kubeconfig.yaml kubectl auth can-i get pods -n devops-demo
KUBECONFIG=/home/ubuntu/jenkins-kubeconfig.yaml kubectl auth can-i get nodes
```

Expected:
- create deployments in devops-demo: `yes`
- get pods in devops-demo: `yes`
- get nodes cluster-wide: `no`

Copy the kubeconfig to your Windows computer:

```powershell
scp -i "$env:USERPROFILE\Downloads\your-key.pem" ubuntu@K3S_PUBLIC_IP:/home/ubuntu/jenkins-kubeconfig.yaml "$env:USERPROFILE\Downloads\jenkins-kubeconfig.yaml"
```

In Jenkins UI:
1. Manage Jenkins → Credentials.
2. System → Global credentials → Add Credentials.
3. Kind: **Secret file**.
4. Upload `jenkins-kubeconfig.yaml`.
5. ID: `k3s-deployer-kubeconfig`.
6. Description: `Restricted K3s deployment credential`.
7. Save.

Delete the downloaded Windows copy after Jenkins stores it. Do not commit this file to GitHub.

The kubeconfig uses the K3s private IP. This works only when Jenkins can reach that private IP through the same VPC or connected private network.

---

# PART E — Create the application in VS Code

## Step 8. Open the project

Extract this ZIP and open the `jenkins-k8s-webhook-demo` folder in VS Code.

Project layout:

```text
jenkins-k8s-webhook-demo/
├── index.html
├── style.css
├── nginx.conf
├── Dockerfile
├── Jenkinsfile
├── requirements-test.txt
├── tests/
│   └── test_site.py
├── k8s/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── servicemonitor.yaml
│   └── jenkins-rbac.yaml
└── scripts/
    └── create-jenkins-kubeconfig.sh
```

The supplied files contain the full code. Review them in VS Code. The key files are explained below.

## Step 9. Understand the application

- `index.html`: page content and a small JavaScript button.
- `style.css`: page styling.
- `nginx.conf`: Nginx site configuration, `/healthz` endpoint and local-only Nginx status endpoint.
- `Dockerfile`: packages the site into an Nginx image.
- `tests/test_site.py`: verifies required page content, stylesheet and health endpoint configuration.

The project is intentionally simple so training time is spent on DevOps.

---

# PART F — Testing before building

## Step 10. Run tests locally in VS Code

Install Python 3 if needed, then in the VS Code terminal:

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
py -m pip install -r requirements-test.txt
py -m pytest -v
```

Expected: four tests pass.

What these tests verify:
1. Homepage exists and has the expected title.
2. Version heading and button exist.
3. CSS file has responsive layout rules.
4. Nginx health endpoint is configured.

**Testing gate:** Jenkins must stop if any test fails. The Docker build and Kubernetes deployment must not run after a failed test stage.

---

# PART G — Docker image

## Step 11. Understand the Dockerfile

```dockerfile
FROM nginx:1.27-alpine
COPY index.html /usr/share/nginx/html/index.html
COPY style.css /usr/share/nginx/html/style.css
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
HEALTHCHECK --interval=20s --timeout=3s --start-period=5s --retries=3   CMD wget -q -O /dev/null http://127.0.0.1/healthz || exit 1
```

Build locally if Docker Desktop is installed:

```powershell
docker build -t jenkins-k8s-webhook-demo:test .
docker run --rm -d --name webapp-test -p 8088:80 jenkins-k8s-webhook-demo:test
```

Open `http://localhost:8088`.

Check:

```powershell
docker ps
docker logs webapp-test
```

Stop the test container:

```powershell
docker stop webapp-test
```

---

# PART H — GitHub and Docker Hub

## Step 12. Create GitHub repository

Create a new GitHub repository:
`jenkins-k8s-webhook-demo`

Do not initialize with README if your local folder already contains project files.

From the VS Code terminal:

```powershell
git init
git branch -M main
git add .
git commit -m "Initial Kubernetes CI/CD project"
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/jenkins-k8s-webhook-demo.git
git push -u origin main
```

Replace `YOUR_GITHUB_USERNAME`.

Confirm all files appear in GitHub, especially `Jenkinsfile` and the `k8s/` folder.

## Step 13. Create Docker Hub repository

1. Sign in to https://hub.docker.com/
2. Create repository `jenkins-k8s-webhook-demo`.
3. Use Public for this training lab.
4. Create a Docker Hub Personal Access Token with read/write permissions.

In Jenkins Credentials → Add Credentials:
- Kind: Username with password.
- Username: Docker Hub username.
- Password: Docker Hub access token.
- ID: `dockerhub-credentials`.

Never put the token in the Jenkinsfile or GitHub.

---

# PART I — Configure the Jenkins pipeline

## Step 14. Update the Jenkinsfile image name

Open `Jenkinsfile` in VS Code and replace:

```groovy
IMAGE_NAME = 'DOCKERHUB_USERNAME/jenkins-k8s-webhook-demo'
```

with your real Docker Hub namespace, for example:

```groovy
IMAGE_NAME = 'mydockerid/jenkins-k8s-webhook-demo'
```

Also update `k8s/deployment.yaml` initial image value:

```yaml
image: mydockerid/jenkins-k8s-webhook-demo:latest
```

Commit and push these changes.

## Step 15. Confirm Jenkins plugins

Jenkins → Manage Jenkins → Plugins.

Install/confirm:
- Git
- Pipeline
- GitHub
- Credentials Binding
- SSH Agent (not required for this Kubernetes kubeconfig deployment path)

The Jenkinsfile uses Pipeline, Git, Credentials Binding and a Secret file credential.

## Step 16. Create Jenkins pipeline job

1. Jenkins Dashboard → New Item.
2. Name: `github-kubernetes-cicd`.
3. Select Pipeline → OK.
4. Under Pipeline, select **Pipeline script from SCM**.
5. SCM: Git.
6. Repository URL: `https://github.com/YOUR_GITHUB_USERNAME/jenkins-k8s-webhook-demo.git`
7. Branch: `*/main`.
8. Script Path: `Jenkinsfile`.
9. Save.

Do not paste the Jenkinsfile into the UI. Jenkins must load the file from GitHub so it is version-controlled.

## Step 17. Understand every Jenkins stage

The included Jenkinsfile runs these stages:

1. Checkout — obtains the GitHub commit.
2. Unit Tests — installs pytest and runs the tests.
3. Build Docker Image — builds a versioned image and `latest`.
4. Push Image to Docker Hub — uses Jenkins credentials.
5. Deploy to Kubernetes — applies manifests, updates the image to the exact build number and waits for rollout.
6. Post-deployment Smoke Test — checks Kubernetes resources and running pods.

The image tag is `$BUILD_NUMBER`. This means each Jenkins build has a unique image version.

## Step 18. First manual build

Click Build Now once.

Open Console Output and inspect the first failing stage if the build fails.

Before a successful first run, verify:
- Jenkins can run `docker`.
- Jenkins can run `kubectl`.
- Docker Hub credential ID is exact.
- Secret file credential ID is exact.
- Jenkins can reach the K3s private IP on port 6443.
- Kubeconfig server field points to the K3s private IP.
- Jenkinsfile image name matches Docker Hub username.

---

# PART J — GitHub webhook

## Step 19. Configure automatic trigger

Jenkins job → Configure → Build Triggers.

Enable:

`GitHub hook trigger for GITScm polling`

Save.

In GitHub:
1. Repository → Settings → Webhooks → Add webhook.
2. Payload URL: `https://YOUR_SECURE_JENKINS_HOST/github-webhook/`
3. Content type: `application/json`.
4. Select Just the push event.
5. Add webhook.

For a temporary lab only, an HTTP URL may be used if Jenkins is deliberately reachable that way. HTTPS is strongly recommended. Do not expose an unsecured Jenkins dashboard publicly.

Check GitHub → Settings → Webhooks → Recent Deliveries. Confirm a successful HTTP response.

---

# PART K — Kubernetes deployment and management

## Step 20. Understand Kubernetes YAML

### Namespace

`k8s/namespace.yaml` creates an isolated namespace named `devops-demo`.

### Deployment

`k8s/deployment.yaml` defines:
- Two replicas.
- Rolling update strategy.
- Nginx web container.
- Nginx Prometheus exporter sidecar.
- Readiness and liveness probes.
- CPU and memory requests/limits.
- Container security settings.

### Service

`k8s/service.yaml` defines:
- NodePort 30080 for the web application.
- Internal service port 9113 for exporter metrics.
- Selector `app: webapp` to route traffic to the Pods.

### ServiceMonitor

`k8s/servicemonitor.yaml` tells Prometheus Operator to scrape the exporter metrics endpoint.

## Step 21. What Jenkins does during Kubernetes deployment

The pipeline runs:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl set image deployment/webapp webapp=DOCKERHUB_USERNAME/jenkins-k8s-webhook-demo:BUILD_NUMBER -n devops-demo
kubectl rollout status deployment/webapp -n devops-demo --timeout=180s
```

The actual Jenkinsfile uses environment variables for the image and build number.

## Step 22. Verify deployment on K3s EC2

```bash
kubectl get nodes -o wide
kubectl get all -n devops-demo
kubectl get pods -n devops-demo -o wide
kubectl get deployment webapp -n devops-demo
kubectl get svc webapp -n devops-demo
kubectl get endpoints webapp -n devops-demo
```

Open the application:

```text
http://K3S_PUBLIC_IP:30080
```

Ensure the K3s EC2 Security Group allows TCP 30080 from your public IP.

## Step 23. Kubernetes operations for teaching

Watch Pods:

```bash
kubectl get pods -n devops-demo -w
```

Describe deployment:

```bash
kubectl describe deployment webapp -n devops-demo
```

View logs:

```bash
kubectl logs -n devops-demo deployment/webapp -c webapp
```

Scale to three replicas:

```bash
kubectl scale deployment webapp --replicas=3 -n devops-demo
kubectl get pods -n devops-demo -w
```

Demonstrate self-healing:

```bash
kubectl delete pod -n devops-demo -l app=webapp
kubectl get pods -n devops-demo -w
```

Kubernetes Deployment creates replacement Pods to maintain the desired replica count.

View rollout history:

```bash
kubectl rollout history deployment/webapp -n devops-demo
```

Rollback:

```bash
kubectl rollout undo deployment/webapp -n devops-demo
kubectl rollout status deployment/webapp -n devops-demo
```

View events:

```bash
kubectl get events -n devops-demo --sort-by=.lastTimestamp
```

Resource usage (requires metrics-server):

```bash
kubectl top nodes
kubectl top pods -n devops-demo
```

K3s normally installs metrics-server. Check:

```bash
kubectl get deployment metrics-server -n kube-system
```

---

# PART L — Prometheus and Grafana monitoring

## Step 24. Install Helm on K3s EC2

Follow the official Helm installation guide:
https://helm.sh/docs/intro/install/

Verify:

```bash
helm version
```

Add Prometheus Community chart repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Create monitoring namespace:

```bash
kubectl create namespace monitoring
```

## Step 25. Install kube-prometheus-stack

Use a strong password for this lab and do not commit it to GitHub:

```bash
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack   --namespace monitoring   --set grafana.adminPassword='CHANGE_TO_A_STRONG_PASSWORD'   --set prometheus.prometheusSpec.retention=3d   --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false   --set prometheus.prometheusSpec.serviceMonitorNamespaceSelector={}
```

Wait for all components:

```bash
kubectl get pods -n monitoring -w
```

Check services:

```bash
kubectl get svc -n monitoring
```

The chart installs Prometheus, Grafana, Prometheus Operator and Kubernetes monitoring components. This is resource-intensive; monitor EC2 memory and disk.

## Step 26. Register the application metrics endpoint

Apply ServiceMonitor:

```bash
kubectl apply -f k8s/servicemonitor.yaml
```

Check:

```bash
kubectl get servicemonitor -n devops-demo
kubectl get svc webapp -n devops-demo
kubectl get endpoints webapp -n devops-demo
```

The exporter sidecar exposes Nginx metrics on port 9113. Nginx status is allowed only from localhost within the Pod; the exporter accesses it locally.

## Step 27. Open Grafana safely using SSH port forwarding

Do not expose Grafana port 3000 publicly.

From your local Windows PowerShell, create an SSH tunnel:

```powershell
ssh -i "$env:USERPROFILE\Downloads\your-key.pem" -L 3000:127.0.0.1:3000 ubuntu@K3S_PUBLIC_IP
```

Keep that SSH session open.

In a second terminal on the K3s EC2, start the port-forward:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 --address 127.0.0.1
```

Open on Windows:

```text
http://localhost:3000
```

Login:
- Username: `admin`
- Password: the password supplied to Helm.

## Step 28. Open Prometheus safely

Create another SSH tunnel from Windows:

```powershell
ssh -i "$env:USERPROFILE\Downloads\your-key.pem" -L 9090:127.0.0.1:9090 ubuntu@K3S_PUBLIC_IP
```

On K3s EC2, in a second terminal:

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 --address 127.0.0.1
```

Open:

```text
http://localhost:9090
```

In Prometheus → Status → Targets, inspect targets. Look for the webapp exporter target.

Generate traffic by refreshing the web application, then query:

```promql
nginx_connections_active
```

Other useful metrics, depending on exporter version:

```promql
nginx_connections_accepted
nginx_connections_handled
nginx_http_requests_total
```

If no app target appears:
- Check `kubectl get servicemonitor -n devops-demo`.
- Check the Service has label `app: webapp`.
- Check Service port name is `metrics`.
- Check ServiceMonitor label `release: monitoring`.
- Check Prometheus targets and Pod logs.

## Step 29. Build a Grafana dashboard

In Grafana:
1. Dashboards → New → New Dashboard.
2. Add visualization.
3. Select Prometheus data source.
4. Query `nginx_connections_active`.
5. Save dashboard as `DevOps Web Application Monitoring`.

You can also import a Kubernetes dashboard from Grafana's dashboard catalog, but review the dashboard source and compatibility before using it.

Monitor:
- Node CPU and memory.
- Pod CPU and memory.
- Pod restarts.
- Deployment availability.
- Nginx active connections and HTTP request metrics.

---

# PART M — Full end-to-end test

## Step 30. Change application version

In VS Code, edit:

```html
<h2 id="version">Version 1</h2>
```

to:

```html
<h2 id="version">Version 2</h2>
```

Commit and push:

```powershell
git add .
git commit -m "Release version 2"
git push origin main
```

Expected automated sequence:

1. GitHub receives the commit.
2. GitHub sends webhook.
3. Jenkins starts automatically.
4. Jenkins checks out the commit.
5. Unit tests run.
6. Docker image is built with the Jenkins build number.
7. Image is pushed to Docker Hub.
8. Jenkins applies Kubernetes manifests.
9. Jenkins updates Deployment image.
10. Kubernetes performs rolling update.
11. Jenkins waits for rollout and verifies Pods.
12. Application serves Version 2.

Verify:

```bash
kubectl rollout status deployment/webapp -n devops-demo
kubectl get pods -n devops-demo
kubectl get deployment webapp -n devops-demo -o jsonpath='{.spec.template.spec.containers[0].image}'
```

Refresh:

```text
http://K3S_PUBLIC_IP:30080
```

## Step 31. Prove the test gate works

Temporarily break a test assertion in `tests/test_site.py`, commit and push.

Expected:
- Jenkins Checkout succeeds.
- Unit Tests fails.
- Docker build does not run.
- Docker Hub push does not run.
- Kubernetes deployment does not run.

Restore the correct assertion, commit and push again. Pipeline should proceed.

---

# PART N — Troubleshooting

| Error | First diagnostic |
|---|---|
| GitHub webhook not triggering | GitHub → Settings → Webhooks → Recent Deliveries |
| Jenkins Docker permission denied | `sudo -u jenkins docker version` |
| Docker Hub 401 | Check token and `dockerhub-credentials` ID |
| kubectl command not found | `sudo -u jenkins which kubectl` |
| Kubernetes connection timeout | Test private IP TCP 6443 and VPC/security groups |
| Kubernetes Forbidden | `KUBECONFIG=... kubectl auth can-i patch deployments -n devops-demo` |
| ImagePullBackOff | `kubectl describe pod -n devops-demo POD_NAME` |
| CrashLoopBackOff | `kubectl logs -n devops-demo POD_NAME -c webapp --previous` |
| Pod not Ready | `kubectl describe pod -n devops-demo POD_NAME` |
| Rollout timeout | `kubectl get pods -n devops-demo -o wide` |
| App unreachable | Check NodePort 30080, Service endpoints and Pod readiness |
| Prometheus target missing | Check ServiceMonitor selector, label and Service port name |
| Grafana login fails | Check Helm values and reset the lab admin password securely |

Useful commands:

```bash
kubectl get events -n devops-demo --sort-by=.lastTimestamp
kubectl describe deployment webapp -n devops-demo
kubectl logs -n devops-demo deployment/webapp -c webapp
kubectl get servicemonitor -n devops-demo
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

---

# PART O — Student practical assessment

| No. | Task | Expected outcome |
|---:|---|---|
| 1 | Create new Kubernetes EC2 | Separate deployment server ready |
| 2 | Install K3s | Kubernetes node Ready |
| 3 | Create namespace and RBAC | Restricted Jenkins identity |
| 4 | Create app in VS Code | Local website runs |
| 5 | Run pytest | All tests pass |
| 6 | Build Docker image | Image builds locally |
| 7 | Push source to GitHub | Repository contains all files |
| 8 | Configure Docker Hub | Image repository ready |
| 9 | Configure Jenkins credentials | Credentials stored securely |
| 10 | Create Pipeline from SCM | Jenkins loads Jenkinsfile |
| 11 | Configure webhook | Push triggers Jenkins |
| 12 | Deploy to Kubernetes | Two Pods become Ready |
| 13 | Scale deployment | Three replicas run |
| 14 | Delete a Pod | Replacement Pod appears |
| 15 | Roll back deployment | Previous revision restored |
| 16 | Install Prometheus/Grafana | Monitoring stack becomes Ready |
| 17 | View Nginx metrics | App target appears in Prometheus |
| 18 | Push Version 2 | New version automatically deployed |

## Interview explanation

**Question: Explain your end-to-end CI/CD project.**

Suggested answer:

"I developed a static web application and stored the source code and Kubernetes manifests in GitHub. When I push a code change, GitHub sends a webhook to Jenkins. Jenkins checks out the commit and runs automated tests. If tests pass, Jenkins builds a Docker image, tags it with the Jenkins build number and pushes it to Docker Hub. Jenkins then uses a restricted Kubernetes service-account credential to update the application Deployment on a separate AWS EC2-hosted K3s cluster. Kubernetes performs a rolling update and maintains the desired number of replicas. I use readiness and liveness probes for application health and Prometheus with Grafana to monitor Kubernetes and Nginx metrics."

---

# PART Q — Cleanup and security

When the lab is finished:

```bash
kubectl delete namespace devops-demo
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring
```

Remove the lab service-account token and role if you are retaining the namespace:

```bash
kubectl delete secret jenkins-deployer-token -n devops-demo
kubectl delete rolebinding jenkins-deployer -n devops-demo
kubectl delete role jenkins-deployer -n devops-demo
kubectl delete serviceaccount jenkins-deployer -n devops-demo
```

Delete the Jenkins Secret file credential when no longer needed. Terminate unused EC2 instances and review EBS volumes and Elastic IP charges.

## Production limitations

This is a training lab, not a production-ready HA platform:
- One K3s node is a single point of failure.
- Jenkins Docker access is highly privileged.
- The lab service-account token is long-lived.
- NodePort is used for simple demonstration; production should use an ingress/load balancer with TLS.
- Monitoring persistence, alert routing, backups and retention need production design.
- Use multiple Kubernetes nodes, protected secrets, short-lived credentials and isolated build agents in production.

## Official documentation

- AWS EC2: https://docs.aws.amazon.com/ec2/
- K3s: https://docs.k3s.io/
- Kubernetes: https://kubernetes.io/docs/home/
- Docker Engine: https://docs.docker.com/engine/
- Docker Hub: https://docs.docker.com/docker-hub/
- Jenkins Pipeline: https://www.jenkins.io/doc/book/pipeline/
- Jenkins GitHub plugin: https://plugins.jenkins.io/github/
- Helm: https://helm.sh/docs/
- Prometheus: https://prometheus.io/docs/
- Grafana: https://grafana.com/docs/
