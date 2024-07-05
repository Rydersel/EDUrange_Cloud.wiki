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

## Flask API (```app.py```)
The Flask API provides two main endpoints: ```/api/start-challenge``` and ```/api/end-challenge```.

### Endpoints
**1. Start Challenge Endpoint** ```POST /api/start-challenge```

**Request Payload:**

```
{
  "user_id": "unique_user_identifier",
  "challenge_image": "docker_image_for_challenge"
}
```
**Response:**

**Success:** Returns the deployment name and the challenge URL.

**Error:** Returns an error message and status code 400 if the request payload is missing required keys.

**Functionality:**

Extracts ```user_id``` and ```challenge_image``` from the request payload.

Calls ```create_pod_service_and_ingress``` to create the necessary Kubernetes resources.

Returns the deployment name and challenge URL on success.

Example:

```
curl -X POST http://<api-url>/api/start-challenge -H "Content-Type: application/json" -d '{"user_id": "user123", "challenge_image": "challenge_image:latest"}'
```

## Ingress Instance Manager (```ingress-instance-manager.py```)
This script contains functions that interact with the Kubernetes API to create and delete resources as needed.




