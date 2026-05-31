 # Self-hosting my Portfolio Website V2 using Kubernetes

This project is meant as a learning tool in order to familiarize myself with Kubernetes. I will be using it to self-host my portfolio website using a 3-tier architecture with Kubernetes pods and monitoring (Prometheus + Grafana).

## Architecture

- Ingress controller
- Frontend deployment with 3 replicas
- Backend deployment with 1 replica
- Database StatefulSet with 3 replicas
- Prometheus and Grafana inside monitoring namespace


## Tech stack

- Kubernetes (Minikube)
- Docker (as driver)
- Prometheus / Grafana
- Nginx
- HTML/CSS(Tailwind)/JavaScript(React)
- Gunicorn
- Python / Flask
- MySQL
- AWS (DynamoDB database used by one of my projects)

## Getting started

- Clone the repository
- Add "192.168.49.2 kubernetes-testing.com" to your hosts file. This will allow you to connect to the website with "kubernetes-testing.com", you can remove it after you are done with the project
- Inside /k8s create a secrets.yaml file based on secrets.example.yaml (for the macronutrient project you will need AWS access keys for a DynamoDB database)
- Start Minikube and run eval $(minikube docker-env)
- Build images inside /backend and /frontend (docker build -t backend:latest ./backend)
- Create monitoring namespace
- Deploy manifests (kubectl apply -f k8s/example.yaml)
- Access the app on "http://localhost"