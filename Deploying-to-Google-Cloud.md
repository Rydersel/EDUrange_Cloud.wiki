# Deploying Challenges to Google Cloud

This guide outlines the steps to deploy a CTF challenge to Google Cloud Platform (GCP) using Kubernetes. It assumes you have a basic understanding of Docker, Kubernetes, and the GCP environment.

## Prerequisites

- A Google Cloud account.
- Google Cloud SDK and `kubectl` command-line tool installed.
- A project set up in GCP.
- Google Kubernetes Engine (GKE) cluster created in your GCP project.
- A Challenge you would like to deploy.

## Steps for Deployment

### 1. Configure gcloud CLI

First, make sure your `gcloud` CLI is authenticated and set to the correct project:

```bash
gcloud auth login
gcloud config set project [YOUR_PROJECT_ID]
```
### 2. Set kubectl to Use Your GKE Cluster
Configure `kubectl` to connect to your GKE cluster:

```bash
gcloud container clusters get-credentials [CLUSTER_NAME] --zone [CLUSTER_ZONE] --project [YOUR_PROJECT_ID]
```

### 3. Dockerize your Challenge and Push it to GCR
Build your Docker image for your challenge and push it to Google Container Registry (GCR):

#### If your local machine is running the same architecture as your server:

```bash
docker build -t gcr.io/[YOUR_PROJECT_ID]/edurange-ctf-backend:[TAG] .
gcloud auth configure-docker
docker push gcr.io/[YOUR_PROJECT_ID]/edurange-ctf-backend:[TAG] 
```


#### If your local machine is running different architecture then your server:

First, ensure you have Docker's buildx installed and set up for multi-platform builds:

```bash
docker buildx create --name mybuilder --use
docker buildx inspect --bootstrap
```

Then, build and push your Docker image specifying the target platforms:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t gcr.io/[YOUR_PROJECT_ID]/edurange-ctf-backend:[TAG] . --push
```

### 4. Update Your Kubernetes Configuration

Ensure your challenge-deployment.yml file uses the image pushed to GCR:

```bash
image: gcr.io/[YOUR_PROJECT_ID]/edurange-ctf-backend:[TAG]
```

### 5. Deploy to Kubernetes

Apply your Kubernetes configurations to deploy your application:

```bash
kubectl apply -f challenges/web/web_1/challenge-deployment.yml
```

### 6. Verify the Deployment

Check the status of your deployment:

```bash
kubectl get deployments
kubectl get pods
```
### 7. Access Your Application

If using a LoadBalancer service type, retrieve your application's external IP:

```bash
kubectl get service edurange-ctf-backend-service
```

For NodePort services, find the IP of your GKE nodes:

```bash
kubectl get nodes -o wide
```

And access your application on the respective IP and port.

#### Cleanup

To avoid incurring unnecessary charges, remember to delete resources not in use:

```bash
kubectl delete -f challenges/web/web_1/challenge-deployment.yml
gcloud container clusters delete [CLUSTER_NAME] --zone [CLUSTER_ZONE]
```











