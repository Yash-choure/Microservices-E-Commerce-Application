# 🛒 Microservices E-Commerce on AWS EKS — End-to-End CI/CD with Jenkins, ECR & Argo CD

A complete **e-commerce platform made of 11 microservices**, deployed on **Amazon EKS** with a fully automated **DevOps pipeline**: infrastructure is provisioned with **Terraform through Jenkins** (state stored in **AWS S3**), every service image is built and pushed to **Amazon ECR**, **Argo CD** (GitOps) delivers the changes to the `dev` namespace on the cluster, and the store is served to users through **Route 53, ACM (SSL/TLS) and an AWS Load Balancer**.

## 🎥 Demo

<!-- Drag-and-drop your .mp4 here while editing on GitHub, or keep it in docs/video/ and use the link below. -->
▶️ [Watch the demo video](docs/Demo.mp4)

---

## 📌 About the Project

Modern applications are split into many small services, and shipping them reliably needs automation from the first commit to the running pod. This project covers that whole journey:

- **Infrastructure as Code**: the VPC network, EKS cluster and ECR are created with Terraform, executed from Jenkins, with the Terraform state kept in AWS S3
- **Continuous Integration**: Jenkins builds the Docker images of all 11 microservices and pushes them to Amazon ECR
- **GitOps Continuous Delivery**: Argo CD watches the Git repository and keeps the `dev` namespace on EKS in sync with it
- **Networking & Traffic**: users reach the store through a custom domain on Route 53, secured with an ACM certificate, behind an AWS Classic Load Balancer

---

## 🏗️ Architecture

![Animated architecture](docs/Architecure.gif)

<details>
<summary>Static version</summary>

![Architecture](docs/architecture.png)

</details>

### 🔄 Deployment flow: from commit to running pod

| Step | What happens |
|------|--------------|
| 1 | Code pushed to **GitHub** triggers the **Jenkins** pipeline |
| 2 | Jenkins runs **Terraform**; the Terraform state is stored in **AWS S3** |
| 3 | Terraform provisions the **VPC network**, **ECR** and the **EKS cluster** |
| 4 | Jenkins connects to the **EC2 jumphost** (private subnet), which manages the EKS cluster |
| 5 | The jumphost **builds the Docker images** and pushes all **11 images to Amazon ECR** |
| 6 | The new image tags are committed to the **Kubernetes manifests in Git** |
| 7 | **Argo CD** syncs the latest manifests from Git |
| 8 | Argo CD applies them to the **`dev` namespace** on EKS; pods pull their images from ECR |

### 🌐 Traffic flow: from user to service

| Step | What happens |
|------|--------------|
| 9 | Users open the **custom domain**; **Route 53** resolves it to the **Load Balancer** |
| 10 | **ACM** provides the SSL/TLS certificate; the **AWS Classic Load Balancer** forwards traffic to the **Frontend Service** |
| 11 | The **frontend** pod serves the page and calls the other microservices over gRPC |

---

## 🧩 Microservices

| # | Service | Language | What it does |
|---|---------|----------|--------------|
| 1 | `frontend` | Go | Web UI; entry point that talks to every other service |
| 2 | `productcatalogservice` | Go | Provides the product list and search |
| 3 | `cartservice` | C# (.NET) | Stores the user's cart in Redis |
| 4 | `currencyservice` | Node.js | Converts prices between currencies |
| 5 | `paymentservice` | Node.js | Validates the card and processes the (mock) payment |
| 6 | `shippingservice` | Go | Calculates shipping cost and handles shipment (mock) |
| 7 | `emailservice` | Python | Sends the order confirmation email (mock) |
| 8 | `checkoutservice` | Go | Orchestrates cart → payment → shipping → email |
| 9 | `recommendationservice` | Python | Suggests products to the user |
| 10 | `adservice` | Java | Serves text ads related to products |
| 11 | `loadgenerator` | Python | Generates realistic user traffic |

Supporting component: **`redis-cart`**, the in-cluster data store for the cart.

---

## 🛠️ Tech Stack

| Area | Tools |
|------|-------|
| Cloud | AWS: EKS, EC2 (jumphost), ECR, VPC with private subnet, S3, Route 53, ACM, Classic Load Balancer, IAM |
| Infrastructure as Code | Terraform (state in S3) |
| CI | Jenkins |
| Container registry | Amazon ECR |
| GitOps / CD | Argo CD |
| Orchestration | Kubernetes |
| Containers | Docker |
| Source control | Git, GitHub |
| Application | Go, C#, Node.js, Python, Java, Redis, gRPC |

---

## ✅ What I Did

- Provisioned the **VPC network, Amazon EKS cluster and ECR** with **Terraform**, run through **Jenkins pipelines**, with the **Terraform state stored in AWS S3**
- Set up an **EC2 jumphost in a private subnet** to manage the cluster and run the build steps
- **Built the Docker images of all 11 microservices and pushed them to Amazon ECR**
- Installed and configured **Argo CD** for **GitOps delivery**, so the `dev` namespace always follows what is in Git
- Deployed the **11 microservices plus Redis** on EKS as Kubernetes workloads
- Exposed the **Frontend Service** through an **AWS Classic Load Balancer**, with a **custom domain on Route 53** and an **SSL/TLS certificate from ACM**
- Verified the full path: **code push → Jenkins → ECR → Argo CD sync → running pods → live store over HTTPS**

---

## 📸 Screenshots

### ⚙️ Jenkins — CI/CD pipelines
| Jenkins dashboard with all pipeline jobs | Service pipeline stage view |
|:--:|:--:|
| ![Jenkins dashboard](docs/Jenkins.png) |

### 🏗️ Terraform — infrastructure created by Jenkins
| Jenkins pipeline creating EKS | Terraform apply output |
|:--:|:--:|
| ![EKS pipeline](docs/images/03-jenkins-eks-pipeline.png) | ![Terraform apply](docs/images/04-terraform-apply.png) |

### 🪣 AWS S3 — Terraform state
![S3 bucket](docs/tfstatefile.png)

### 📦 Amazon ECR — Docker images
![ECR repositories](docs/ECR.png)

### ☸️ Amazon EKS — Kubernetes cluster
| EKS cluster in AWS Console | Worker nodes |
|:--:|:--:|
| ![EKS cluster](docs/CLuster.png) | 

### 🔁 Argo CD — GitOps delivery
| Applications Synced and Healthy | Application resource tree |
|:--:|:--:|
| ![Argo CD apps](docs/argocd.png) | 
### 🧪 Kubernetes — workloads running
![Pods and services](docs/ec2.png)

### 📊 Grafana — monitoring dashboard
![Grafana dashboard](docs/Grafana.png)

### 🌐 The live store
| Home page | Checkout / order confirmation |
|:--:|:--:|
| ![Home page](docs/Homepage.png) | ![Order confirmation](docs/images/12-store-order.png) |

---

## 💡 Key Learnings

- How **Infrastructure as Code** with Terraform makes an EKS environment repeatable
- How to build **independent CI pipelines** for each microservice with Jenkins
- How **Amazon ECR** fits between the build stage and the cluster
- How **GitOps with Argo CD** keeps the cluster in sync with Git and removes manual `kubectl` deployments
- How **Route 53, ACM and a Load Balancer** put a custom domain with HTTPS in front of the cluster
- How traffic travels from the **internet → Route 53 → load balancer → frontend → backend services**

---

## Credits

The application is based on Google Cloud's open-source [microservices-demo (Online Boutique)](https://github.com/GoogleCloudPlatform/microservices-demo). My work in this repository is the infrastructure, CI/CD pipelines, GitOps delivery and EKS deployment around it.

---
