kubectl

The kubelet is the primary “node agent” that runs on each node.

- kubeadm
- kubelet
- minikube
- kubernetes operators
- https://rook.io/
- helm

## Kinds

### Pod
A group of one or more containers (such as Docker containers), with shared storage/network, and a specification for how to run the containers.

Containers within a pod share an IP address and port space, and can find each other via localhost.

In terms of Docker constructs, a pod is modelled as a group of Docker containers with shared namespaces and shared volumes.


### ReplicaSet
A ReplicaSet ensures that a specified number of pod replicas are running at any given time.

We recommend using Deployments instead of directly using ReplicaSets.

### Deployment
Deploys ReplicaSets of Pods