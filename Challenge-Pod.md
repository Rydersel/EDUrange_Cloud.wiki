# Overview

The challenge pod is a key component in the [Instance Manager](Instance-Manager) system, responsible for providing an isolated environment where users can interact with and solve challenges. This documentation outlines the structure and functionality of the challenge pod.

The challenge pod is dynamically created and deleted by the [Instance Manager ](Instance-Manager) in a Kubernetes cluster. It consists of three containers:

**1. Challenge OS:** The environment where the actual challenge exists.

**2. WebOS:** A Next.js web app that simulates the look of an operating system. Users interact with the challenge through this interface, specifically using the terminal app.

**3. Bridge:** A Flask app that connects to the Challenge OS container via a WebSocket and facilitates command execution from the WebOS to the Challenge OS.
