
# 🚀 Automated CI/CD Deployment Pipeline

This repository contains a fully automated Continuous Integration and Continuous Deployment (CI/CD) pipeline built using **GitHub Actions**, **Docker**, and **AWS EC2**.

---

## 📌 Pipeline Architecture & Flow


```

[ Git Push (main) ] ──> [ Build Image ] ──> [ Push to Docker Hub ]
│
▼
[ Live Verification ] <── [ Health Check ] <── [ SSH & Deploy to EC2 ]

```

1. **Trigger:** Pipeline automatically executes when code is pushed to the `main` branch.
2. **Build:** GitHub Actions builds a new Docker image from the `Dockerfile`.
3. **Publish:** The generated image is pushed to **Docker Hub** with the `:latest` tag.
4. **Deploy:** GitHub Actions SSHs into the **AWS EC2** instance, pulls the fresh image, and restarts the container.
5. **Verify:** A post-deployment health check (`curl`) validates whether the application is live and responding.

---

## 🛠️ Project Structure

```text
├── .github/
│   └── workflows/
│       └── main.yml        # GitHub Actions CI/CD Pipeline Workflow
├── Dockerfile              # Container configuration file
├── index.html              # Web application entry point
└── README.md               # Project documentation

```

---

## 🔒 Security & Secret Management

No sensitive data, SSH keys, or passwords are hardcoded in this repository. All credentials are securely stored using **GitHub Secrets**:

| Secret Name | Description |
| --- | --- |
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub Personal Access Token (PAT) |
| `EC2_HOST` | AWS EC2 Public IP address |
| `EC2_USERNAME` | SSH username (`ubuntu`) |
| `EC2_SSH_KEY` | Private `.pem` key for SSH authentication |

---

## 🚦 Automated Deployment Failure Check

To prevent failed or broken deployments, the pipeline includes an automated health check step post-container startup:

```yaml
# Inline Health Check Snippet
sleep 3
if curl -s -f http://localhost:8080 > /dev/null; then
  echo "SUCCESS: Container is live and responding!"
else
  echo "FAILURE: Container failed to respond!"
  exit 1
fi

```

If the container crashes or fails to respond on port `8080`, the pipeline marks the deployment job as **Failed (❌)** and halts execution immediately.

---

## 🌐 Live Application Verification

Once the GitHub Actions workflow turns green (✔️), you can access the live application at:

`http://<YOUR_EC2_PUBLIC_IP>:8080`

```

```
