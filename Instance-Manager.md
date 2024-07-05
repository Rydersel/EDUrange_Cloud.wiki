The Instance Manager system orchestrates the creation and management of [challenge pods](Challenge-Pod) for users in a Kubernetes cluster. This section overviews the Instance Manager's components and explains how it functions.

> [!IMPORTANT]  
> Prerequisites:
> 1. Basic understanding of [Kubernetes](Introduction-to-Kubernetes)
> 2. Familiarity with reading [UML Sequence diagrams ](https://www.geeksforgeeks.org/unified-modeling-language-uml-sequence-diagrams/)(Highly Recommended)

# Overview of Components
**1.Flask API (app.py)**

``* Provides RESTful endpoints to start and end challenge environments. 

``* Uses the Kubernetes API to create and manage resources in the cluster.

**2.Ingress Instance Manager (ingress-instance-manager.py):**