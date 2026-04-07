# PayPal Phishing Lab — Kubernetes Project

> **Educational Purpose Only** — This project is built for learning Kubernetes, Docker, and networking concepts in a controlled lab environment. Do not use outside of authorized educational settings.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Step-by-Step Breakdown](#step-by-step-breakdown)
- [How to Run](#how-to-run)
- [Verification](#verification)
- [Author](#author)

---

## Project Overview

This project simulates a full-stack web application deployed on a local Kubernetes cluster using Minikube. It consists of three components:

- **Frontend** — A PayPal-style Arabic login page served by Nginx
- **Backend** — A Python Flask API that receives form submissions and stores them in a database
- **Database** — A MySQL instance with persistent storage

The goal is to practice real-world Kubernetes concepts including Deployments, Services, PersistentVolumes, Ingress, Role-Based Access Control, TLS certificates, and kubeconfig user management.

---

## Architecture

```
                        [ Browser ]
                            |
                    http://paypal.local
                            |
                     [ Ingress (Nginx) ]
                      /              \
           [ frontend-service ]   [ backend-service ]
                  |                       |
        [ Frontend Pod ]          [ Backend Pod ]
          Nginx + HTML              Flask + Python
               |                        |
        [ frontend-pvc ]        [ mysql-service ]
        [ frontend-pv  ]               |
               |               [ Database Pod ]
        GitHub (init)            MySQL 8.0
                                       |
                                [ database-pvc ]
                                [ database-pv  ]
```

---

## Project Structure

```
phishing-directory/
│
├── frontend/
│   ├── html/
│   │   └── index.html               # PayPal-style Arabic login page
│   └── Dockerfile                   # Alpine 3.18 + Nginx
│
├── Backend/
│   ├── app.py                       # Flask API — receives and stores credentials
│   ├── requirements.txt             # Flask, mysql-connector, gunicorn
│   └── Dockerfile                   # Python Alpine image
│
└── project-files/
    ├── role.yaml                    # Kubernetes RBAC Role
    ├── rolebinding.yaml             # Binds Role to project-user
    ├── frontend-pv-pvc.yaml         # PV and PVC for frontend HTML
    ├── frontend-deployment.yaml     # Frontend Deployment with init container
    ├── backend-deployment.yaml      # Backend Deployment
    ├── database-pv-pvc.yaml         # PV and PVC for MySQL data
    ├── database-deployment.yaml     # MySQL Deployment
    ├── services.yaml                # ClusterIP services for all three components
    └── ingress.yaml                 # Ingress resource mapped to paypal.local
```

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Minikube | Local Kubernetes cluster |
| Docker | Containerizing frontend and backend |
| Docker Hub | Hosting built images |
| Kubernetes | Orchestrating all containers |
| Nginx | Serving the frontend HTML page |
| Python / Flask | Backend API |
| MySQL 8.0 | Storing submitted credentials |
| Kubernetes Ingress | Exposing the app to external clients |
| RBAC | Role-based access control for project-user |
| OpenSSL | Generating TLS key and certificate |
| GitHub | Hosting index.html for the init container |

---

## Step-by-Step Breakdown

### Directory Structure
Created the base project layout with frontend/html, Backend, and project-files directories to organize all application and Kubernetes configuration files.

### Frontend
An Arabic-language PayPal-style login page. It submits credentials via HTTP POST to the backend /submit endpoint when the user clicks the login button.

### Frontend Dockerfile
Uses alpine:3.18 as the base image. Installs Nginx, copies index.html into /usr/share/nginx/html, and runs Nginx in the foreground so the container stays alive.

### Backend Dockerfile
Uses python:3.11-alpine. Installs dependencies from requirements.txt including Flask, mysql-connector-python, and gunicorn. Runs the Flask app via Gunicorn on port 5000.

### Docker Hub
Both images are built locally and pushed to Docker Hub so Kubernetes can pull them during deployment without needing local image access.

### GitHub
The index.html file is pushed to this repository. The Kubernetes init container pulls it directly from the raw GitHub URL at pod startup and places it into the shared PersistentVolume.

### TLS Certificates
Generated using OpenSSL and signed by the Minikube CA. The project.key and project.crt files are used to authenticate project-user with the Kubernetes API server.

### Kubeconfig User and Context
The project-user is registered in kubeconfig using the generated certificate and key. A context named project is created that points to this user and the Minikube cluster.

### RBAC — Role and RoleBinding
A Role is defined that grants permissions on pods, services, deployments, PersistentVolumeClaims, and ingresses within the default namespace. A RoleBinding assigns this Role to project-user.

### PersistentVolumes
Two PV/PVC pairs are created. One for the frontend HTML storage (256Mi) and one for MySQL data persistence (1Gi), both using hostPath on Minikube.

### Frontend Deployment
Contains two containers. The init container pulls index.html from this GitHub repository using curl and writes it to the shared PVC. The main Nginx container mounts the same PVC and serves the file.

### Backend Deployment
Runs the Flask Docker image pulled from Docker Hub. Connects to MySQL using environment variables for host, user, password, and database name.

### Database Deployment
Runs mysql:8.0 and mounts the database PVC to /var/lib/mysql to ensure data persists across pod restarts.

### ClusterIP Services
Three internal services are created: frontend-service on port 80, backend-service on port 5000, and mysql-service on port 3306. These allow pods to communicate with each other by service name.

### Ingress
An Nginx Ingress resource routes external HTTP traffic from the hostname paypal.local to the frontend and backend services based on the request path.

### /etc/hosts Entry
The Minikube IP is mapped to paypal.local in the system hosts file so the browser can resolve the custom hostname to the cluster.

### Verification
After accessing http://paypal.local and submitting the login form, the stored credentials are verified directly inside the running MySQL pod using the mysql CLI.

---

## How to Run

```bash
# Start Minikube and enable Ingress
minikube start
minikube addons enable ingress

# Apply RBAC
kubectl apply -f project-files/role.yaml
kubectl apply -f project-files/rolebinding.yaml

# Apply storage
kubectl apply -f project-files/frontend-pv-pvc.yaml
kubectl apply -f project-files/database-pv-pvc.yaml

# Apply deployments
kubectl apply -f project-files/frontend-deployment.yaml
kubectl apply -f project-files/backend-deployment.yaml
kubectl apply -f project-files/database-deployment.yaml

# Apply services and ingress
kubectl apply -f project-files/services.yaml
kubectl apply -f project-files/ingress.yaml

# Add hostname to hosts file
echo "$(minikube ip)  paypal.local" | sudo tee -a /etc/hosts

# Open in browser
# http://paypal.local
```

---

## Verification

After submitting credentials through the login page, verify they were stored in the database:

```bash
kubectl exec -it $(kubectl get pod -l app=database -o name) -- \
  mysql -udemo -pdemo phishing_database -e "SELECT * FROM credentials;"
```

---

## Author

Abdulrahman Yasser
https://github.com/AbdulrahmanYasser27
