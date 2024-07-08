# Overview

The challenge pod is a key component in the [Instance Manager](Instance-Manager) system. It provides an isolated environment where users can interact with and solve challenges. This documentation outlines the structure and functionality of the challenge pod.

The challenge pod is dynamically created and deleted by the [Instance Manager](Instance-Manager) in a Kubernetes cluster. It consists of three containers:
**1. Challenge OS**
**2. WebOS**
**3. Bridge**