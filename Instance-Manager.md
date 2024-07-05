The Instance Manager system orchestrates the creation and management of [challenge pods](Challenge-Pod) for users in a Kubernetes cluster. This section overviews the Instance Manager's components and explains how it functions.

> [!IMPORTANT]  
> Prerequisites:
> 1. Basic understanding of [Kubernetes](Introduction-to-Kubernetes)
> 2. Familiarity with reading [UML Sequence diagrams ](https://www.geeksforgeeks.org/unified-modeling-language-uml-sequence-diagrams/)(Highly Recommended)

# Overview of Components

**Flask API (app.py):**

1. Provides RESTful endpoints to start and end challenge environments. 

2. Uses the Kubernetes API to create and manage resources in the cluster.

**Ingress Instance Manager (ingress-instance-manager.py):**

1. Handles the creation of Kubernetes resources (pods, services, ingress) based on user requests.

2. Manages the configuration and deployment of [challenge pods](Challenge-Pod).

**YAML Template (challenge-template.yaml):**

1. Defines the structure and configuration of the Kubernetes resources needed for a challenge environment. 

![Challenge Creation Diagram](https://github.com/Rydersel/EDUrange_Cloud/blob/master/assets/Challenge-Creation-Diagram.svg)

__UML Sequence Diagram of challenge creation using the Instance Manager (via Flask API)__

# Flask API (```app.py```)
The Flask API provides two main endpoints: ```/api/start-challenge``` and ```/api/end-challenge```.

## Endpoints
**Start Challenge Endpoint ```POST /api/start-challenge```**


