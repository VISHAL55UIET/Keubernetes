# Kubernetes Fundamentals — Minikube, Pods, Namespaces & ReplicaSets

A hands-on Kubernetes fundamentals repository focused on understanding and implementing core Kubernetes workload primitives using **Minikube and Docker Desktop**.

The repository demonstrates how Kubernetes schedules workloads, maintains the desired state of applications, isolates resources using namespaces, and continuously reconciles Pods through ReplicaSets.

---

## Overview

This project was built as a practical exploration of Kubernetes fundamentals rather than a purely theoretical exercise.

The implementation covers:

* Kubernetes cluster setup using Minikube
* Docker-based Kubernetes runtime
* Kubernetes control-plane verification
* Pod creation and inspection
* Pod lifecycle and troubleshooting
* Kubernetes Namespaces
* ReplicaSets
* Declarative Kubernetes manifests
* Replica management and self-healing
* Labels and selectors
* Container ports
* Kubernetes CLI (`kubectl`)
* Basic Kubernetes resource inspection

The primary goal is to understand the relationship between Kubernetes resources and how the Kubernetes control plane continuously moves the cluster toward the desired state defined by the user.

---

# Architecture

The fundamental workload relationship explored in this project is:

```text
                    Kubernetes Cluster
                           |
                           v
                      Namespace
                           |
                           v
                      ReplicaSet
                           |
              +------------+------------+
              |            |            |
              v            v            v
            Pod          Pod          Pod
              |            |            |
              v            v            v
          Container    Container    Container
              |            |            |
              +------------+------------+
                           |
                         Nginx
```

For a ReplicaSet configured with three replicas:

```text
Desired State
     |
     | replicas = 3
     v
+----------------+
|   ReplicaSet   |
+----------------+
       |
       | reconciliation
       v
+------+------+------+
|      |      |      |
Pod 1  Pod 2  Pod 3
```

If one Pod disappears:

```text
Before:

Pod 1   Pod 2   Pod 3
  |       |       |
  +-------+-------+
          |
       ReplicaSet
          |
       replicas = 3


Pod 2 deleted
       |
       v

Pod 1   Pod 3
  |       |
  +-------+
      |
ReplicaSet detects:
Current = 2
Desired = 3
      |
      v
Creates replacement Pod
      |
      v

Pod 1   Pod 3   Pod 4
```

This demonstrates one of the core Kubernetes principles:

> Kubernetes is a desired-state system. Controllers continuously reconcile the actual cluster state with the declared desired state.

---

# Technology Stack

| Technology     | Purpose                            |
| -------------- | ---------------------------------- |
| Kubernetes     | Container orchestration            |
| Minikube       | Local Kubernetes cluster           |
| Docker Desktop | Container runtime                  |
| kubectl        | Kubernetes CLI                     |
| YAML           | Declarative resource configuration |
| Nginx          | Example container workload         |
| Windows        | Development environment            |

---

# Environment

The project was developed and tested with:

```text
Operating System : Windows 11
Minikube         : v1.38.1
Kubernetes       : v1.35.1
Docker            : Docker Desktop
Driver           : Docker
```

---

# Prerequisites

Before running the project, install:

1. Docker Desktop
2. Minikube
3. kubectl

Verify the installation:

```bash
docker --version
minikube version
kubectl version --client
```

---

# Starting the Kubernetes Cluster

Start Minikube using the Docker driver:

```bash
minikube start --driver=docker
```

Verify cluster health:

```bash
minikube status
```

Expected state:

```text
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

Verify the Kubernetes node:

```bash
kubectl get nodes
```

Expected result:

```text
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   ...   v1.35.1
```

Inspect all system Pods:

```bash
kubectl get pods -A
```

Typical Kubernetes system components include:

```text
coredns
etcd
kube-apiserver
kube-controller-manager
kube-proxy
kube-scheduler
storage-provisioner
```

---

# 1. Kubernetes Pod

A **Pod** is the smallest deployable unit in Kubernetes.

A Pod provides the execution environment for one or more containers.

For a simple workload:

```text
Pod
 |
 +-- Container
       |
       +-- Nginx
```

A basic Pod manifest:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: my-nginx
  labels:
    app: my-nginx

spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

Apply the manifest:

```bash
kubectl apply -f my-pod.yml
```

Verify:

```bash
kubectl get pods
```

Detailed inspection:

```bash
kubectl describe pod my-nginx
```

The `describe` command is especially useful when debugging:

* Scheduling failures
* Image pull failures
* Container startup problems
* Resource issues
* Volume mounting problems
* Networking issues
* Kubernetes events

Inspect Pod networking information:

```bash
kubectl get pod my-nginx -o wide
```

---

# 2. Pod Lifecycle

A Pod generally moves through states such as:

```text
Pending
   |
   v
Running
   |
   +------> Succeeded
   |
   +------> Failed
```

Common statuses encountered during Kubernetes troubleshooting include:

```text
Pending
ContainerCreating
Running
Completed
Error
CrashLoopBackOff
ImagePullBackOff
```

A production engineer should not rely only on:

```bash
kubectl get pods
```

For deeper investigation:

```bash
kubectl describe pod <pod-name>
```

and:

```bash
kubectl logs <pod-name>
```

are essential diagnostic commands.

---

# 3. Kubernetes Namespace

Namespaces provide logical isolation within a Kubernetes cluster.

Conceptually:

```text
Kubernetes Cluster
|
+-- default
|    |
|    +-- application-a
|
+-- development
|    |
|    +-- backend
|    +-- database
|
+-- production
     |
     +-- backend
     +-- database
```

List namespaces:

```bash
kubectl get namespaces
```

or:

```bash
kubectl get ns
```

Create a namespace:

```bash
kubectl create namespace development
```

Run a Pod inside the namespace:

```bash
kubectl run nginx-dev \
  --image=nginx \
  --namespace=development
```

Inspect Pods in a specific namespace:

```bash
kubectl get pods -n development
```

Inspect Pods across all namespaces:

```bash
kubectl get pods -A
```

Namespaces are useful for organizing environments, teams, applications, and access boundaries.

---

# 4. ReplicaSet

A ReplicaSet ensures that a specified number of Pod replicas are running at any given time.

Example:

```text
ReplicaSet
    |
    +-- Pod
    |
    +-- Pod
    |
    +-- Pod
```

If:

```yaml
replicas: 3
```

the ReplicaSet continuously attempts to maintain three matching Pods.

---

# ReplicaSet Manifest

Example `my-replicaset.yml`:

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: my-nginx-rs

spec:
  replicas: 3

  selector:
    matchLabels:
      app: my-nginx

  template:
    metadata:
      labels:
        app: my-nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

Apply the ReplicaSet:

```bash
kubectl apply -f my-replicaset.yml
```

Verify:

```bash
kubectl get replicasets
```

Short form:

```bash
kubectl get rs
```

Expected:

```text
NAME          DESIRED   CURRENT   READY
my-nginx-rs   3         3         3
```

Inspect the Pods:

```bash
kubectl get pods
```

The ReplicaSet should create three Pods.

---

# ReplicaSet Self-Healing

One of the most important practical demonstrations in this project is ReplicaSet self-healing.

List Pods:

```bash
kubectl get pods
```

Delete one ReplicaSet-managed Pod:

```bash
kubectl delete pod <pod-name>
```

Immediately inspect the Pods:

```bash
kubectl get pods
```

Kubernetes detects:

```text
Desired Pods = 3
Current Pods = 2
```

The ReplicaSet controller reconciles the difference and creates a replacement Pod.

Eventually:

```text
Desired = 3
Current = 3
Ready   = 3
```

This is Kubernetes reconciliation in action.

---

# Labels and Selectors

Labels are key/value metadata attached to Kubernetes resources.

Example:

```yaml
labels:
  app: my-nginx
```

The ReplicaSet uses a selector:

```yaml
selector:
  matchLabels:
    app: my-nginx
```

The selector identifies which Pods belong to the ReplicaSet.

The relationship is:

```text
ReplicaSet Selector
       |
       | app = my-nginx
       v
+----------------------+
| Pod                   |
| labels:               |
|   app: my-nginx       |
+----------------------+
```

The following two values must match:

```yaml
selector:
  matchLabels:
    app: my-nginx
```

and:

```yaml
template:
  metadata:
    labels:
      app: my-nginx
```

Incorrect labels/selectors can cause unexpected ReplicaSet behavior.

---

# Desired State vs Actual State

Kubernetes is fundamentally based on declarative configuration.

Instead of telling Kubernetes:

```text
"Create Pod 1"
"Create Pod 2"
"Create Pod 3"
```

we declare:

```yaml
replicas: 3
```

Kubernetes controllers determine how to achieve that state.

Conceptually:

```text
              Desired State
                   |
                   v
            Kubernetes API
                   |
                   v
             Controller
                   |
                   v
             Actual State
                   |
                   v
              Reconcile
                   |
             +-----+-----+
             |           |
          Match       Difference
             |           |
             v           v
          Nothing      Create/Delete
                       resources
```

This reconciliation model is one of the most important concepts in Kubernetes.

---

# Essential kubectl Commands

## Cluster

```bash
kubectl cluster-info
kubectl get nodes
kubectl get nodes -o wide
```

## Pods

```bash
kubectl get pods
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl delete pod <pod-name>
kubectl exec -it <pod-name> -- /bin/bash
```

## Namespaces

```bash
kubectl get namespaces
kubectl create namespace <namespace>
kubectl get pods -n <namespace>
kubectl get all -n <namespace>
```

## ReplicaSets

```bash
kubectl get replicasets
kubectl get rs
kubectl describe rs <replicaset-name>
kubectl delete rs <replicaset-name>
```

## YAML

```bash
kubectl apply -f <file>.yml
kubectl delete -f <file>.yml
```

---

# Troubleshooting Workflow

When a Kubernetes workload is not behaving correctly, use a structured debugging process.

### 1. Check the resource

```bash
kubectl get pods
```

### 2. Get detailed information

```bash
kubectl describe pod <pod-name>
```

### 3. Check application logs

```bash
kubectl logs <pod-name>
```

### 4. Inspect networking information

```bash
kubectl get pod <pod-name> -o wide
```

### 5. Check events

```bash
kubectl get events --sort-by=.lastTimestamp
```

### 6. Inspect ReplicaSet state

```bash
kubectl get rs
kubectl describe rs <replicaset-name>
```

This workflow helps distinguish between:

```text
Scheduling issue
      ↓
Container issue
      ↓
Image issue
      ↓
Configuration issue
      ↓
Networking issue
      ↓
Application issue
```

---

# Important Kubernetes Concepts

## Pod

The execution unit that contains one or more containers.

## Namespace

Logical isolation and organization boundary within a cluster.

## ReplicaSet

Maintains the desired number of matching Pods.

## Deployment

Higher-level workload controller that manages ReplicaSets and provides rollout and rollback capabilities.

## Service

Provides stable networking and discovery for Pods.

## ConfigMap

Stores non-sensitive configuration.

## Secret

Stores sensitive configuration data.

## PersistentVolume

Represents persistent storage available to Kubernetes.

## PersistentVolumeClaim

Represents an application's request for persistent storage.

## StatefulSet

Manages stateful workloads requiring stable identity and storage characteristics.

---

# Why Deployments Are Normally Preferred Over Direct ReplicaSets

Although this project demonstrates ReplicaSets directly for learning purposes, production applications generally use:

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pods
```

A Deployment provides capabilities such as:

* Rolling updates
* Rollbacks
* Revision history
* Replica management
* Declarative application updates

Therefore, a typical production workload should generally be represented by a Deployment rather than manually managing a ReplicaSet.

---

# Project Structure

```text
Keubernetes/
│
├── my-pod.yml
├── my-replicaset.yml
└── README.md
```

The repository intentionally keeps the initial manifests simple so that each Kubernetes primitive can be understood independently before introducing more advanced configuration.

---

# Learning Progression

The concepts in this repository follow this progression:

```text
Kubernetes Fundamentals
        |
        v
      Pod
        |
        v
   Namespace
        |
        v
   ReplicaSet
        |
        v
   Deployment
        |
        v
     Service
        |
        v
 Persistent Storage
        |
        v
   StatefulSet
```

This progression builds from basic workload execution toward production-oriented Kubernetes architecture.

---

# Production Considerations

The manifests in this repository are intentionally minimal for learning purposes.

Production Kubernetes workloads should additionally consider:

* CPU and memory requests
* CPU and memory limits
* Liveness probes
* Readiness probes
* Startup probes
* Resource quotas
* Network policies
* Secrets management
* ConfigMaps
* Persistent storage
* Security contexts
* Service accounts
* RBAC
* Pod disruption budgets
* Horizontal Pod Autoscaling
* Rolling update strategies
* Image version pinning
* Container security
* Observability
* Logging
* Metrics
* Tracing

For example, production workloads should generally avoid relying indefinitely on:

```yaml
image: nginx:latest
```

Instead, use a specific version:

```yaml
image: nginx:1.27
```

This improves reproducibility and reduces unexpected changes caused by mutable image tags.

---

# Key Engineering Takeaways

This project demonstrates several foundational Kubernetes engineering principles:

### 1. Kubernetes is declarative

You define the desired state, and Kubernetes works toward achieving it.

### 2. Controllers provide reconciliation

Controllers continuously compare desired state with actual state and take corrective action.

### 3. Pods are ephemeral

Applications should not assume that a Pod has a permanent identity or lifetime.

### 4. ReplicaSets provide self-healing

A ReplicaSet replaces missing Pods to maintain the desired replica count.

### 5. Labels and selectors connect resources

Controllers use selectors to identify the resources they manage.

### 6. Namespaces provide logical organization

Namespaces help separate and organize workloads within a cluster.

### 7. Deployments are the normal application abstraction

Deployments provide controlled application lifecycle management on top of ReplicaSets.

---

# Next Steps

The next stage of this Kubernetes learning path is to build upon these fundamentals with:

```text
Deployment
   ↓
Service
   ↓
ConfigMap
   ↓
Secret
   ↓
PersistentVolume
   ↓
PersistentVolumeClaim
   ↓
StatefulSet
   ↓
Spring Boot Application
   ↓
Docker Image
   ↓
Kubernetes Deployment
   ↓
Production-style Application Architecture
```

The eventual objective is to deploy a real **Spring Boot backend** into Kubernetes and implement service discovery, configuration management, persistent storage, health checks, scaling, and rolling updates.

---

# Conclusion

This repository represents a practical foundation for understanding Kubernetes workload management.

Rather than treating Kubernetes as a collection of CLI commands, the implementation focuses on the underlying engineering model:

```text
Desired State
      ↓
Kubernetes API
      ↓
Controllers
      ↓
Reconciliation
      ↓
Pods / Containers
      ↓
Application
```

Understanding this model is essential before moving into advanced Kubernetes topics such as Deployments, Services, persistent storage, StatefulSets, autoscaling, observability, and production-grade cluster operations.
