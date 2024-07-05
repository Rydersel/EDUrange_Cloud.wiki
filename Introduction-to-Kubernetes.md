> [!NOTE] 
> Prerequisites:
> 1. Basic understanding of [Docker]((https://github.com/Rydersel/EDUrange_Cloud/wiki/Introduction-to-Docker)

## What is Kubernetes?
[Kubernetes](https://kubernetes.io/) is an open-source container orchestration platform that automates the deployment, scaling, and management of containerized applications. A container is a lightweight, standalone executable package that includes everything needed to run a piece of software, such as code, runtime, libraries, and system tools. Kubernetes groups containers into logical units called "pods" for easy management and discovery.

 

Kubernetes offers several advantages over traditional architecture. In a traditional setup, applications often run on dedicated servers or virtual machines, which can lead to inefficient resource usage and scaling challenges. Kubernetes, however, abstracts the underlying hardware, allowing containers to be deployed and managed consistently across different environments. It automates many operational tasks, such as load balancing, scaling, and recovery from failures, leading to higher availability and efficient resource utilization. Kubernetes also supports a microservices architecture, where applications are broken down into smaller, independent services that can be developed, deployed, and scaled separately. This results in more modular and maintainable systems.

 

Kubernetes provides a framework to run distributed systems resiliently. It manages the lifecycle of containers, ensures there is always the desired number of containers running and handles scaling and recovery from failures. This allows developers to focus on building applications without worrying about the underlying infrastructure.