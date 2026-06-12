 EKS Version: 1.33 Current: 1.35

## `kubectl config` — Kubernetes Configuration 

**`kubectl config` is used to manage kubeconfig files that define clusters, users, and contexts, allowing switching and authentication across multiple Kubernetes environments.**

Default file:

```text
~/.kube/config
```

It contains:

* Clusters (API endpoints)
* Users (credentials)
* Contexts (cluster + user mapping)

# 1. What is kubeconfig?

A kubeconfig file defines **how kubectl connects to clusters**.

Example structure:

```yaml
clusters:
- name: prod-cluster
  cluster:
    server: https://1.2.3.4:6443

users:
- name: dev-user
  user:
    token: abc123

contexts:
- name: prod-context
  context:
    cluster: prod-cluster
    user: dev-user

current-context: prod-context
```

---

# 2. Key Concept: Context

A **context = cluster + user + namespace**

Example:

```text id="ctx1"
prod-context = prod-cluster + dev-user + default namespace
```
# kubectl cluster-info - View control plane endpoints and services.


# 3. Common `kubectl config` Commands

---

## View current config

```bash
kubectl config view
```
## Show current context. Display the active cluster context.

```bash
kubectl config current-context
```

## List all contexts.List all available cluster contexts.

```bash
kubectl config get-contexts
```

Output:

```text 
CURRENT   NAME           CLUSTER        AUTHINFO
*         prod-context   prod-cluster  dev-user
          dev-context    dev-cluster   dev-user
```

## Switch context. Switch to another cluster context.

```bash
kubectl config use-context dev-context
```

Now kubectl points to a different cluster.

## Permanently save the namespace for all subsequent kubectl commands in that context.

```bash
kubectl config set-context --current --namespace=backend
```
## Add a new cluster

```bash
kubectl config set-cluster dev-cluster \
  --server=https://dev-api:6443
```

## Add user credentials

```bash
kubectl config set-credentials dev-user \
  --token=abc123
```
## Create a context

```bash
kubectl config set-context dev-context \
  --cluster=dev-cluster \
  --user=dev-user \
  --namespace=default
```

---

# 4. Merge Multiple kubeconfig files

Very common in real projects:

```bash
KUBECONFIG=~/.kube/config:prod-config.yaml
```

Merge:

```bash
kubectl config view --merge
```

---

# 5. Switch between multiple clusters

Example:

```text id="multi"
dev-cluster
qa-cluster
prod-cluster
```

Switch:

```bash
kubectl config use-context prod-context
```

---

# 6. Delete context / cluster / user

```bash
kubectl config delete-context dev-context
kubectl config delete-cluster dev-cluster
kubectl config delete-user dev-user
```

---

# 7. Real Production Use Case

A DevOps engineer typically manages:

```text id="real"
dev-cluster
staging-cluster
prod-cluster
```

Workflow:

```text id="flow"
Develop → dev-context
Test → staging-context
Deploy → prod-context
```

---

# 8. Security Concept (Senior-level)

kubeconfig may contain:

* Tokens
* Client certificates
* Cluster endpoints

👉 So:

* Do not commit to Git
* Use IAM/OIDC when possible
* Rotate credentials regularly

---

# 9. Difference: Context vs Cluster

| Concept | Meaning                                   |
| ------- | ----------------------------------------- |
| Cluster | Kubernetes API endpoint                   |
| User    | Credentials                               |
| Context | Combination of cluster + user + namespace |

---

# 10. Senior Interview Questions

### Q1. What happens when you switch context?

```bash
kubectl config use-context prod
```

Answer:

> kubectl changes the active cluster, user credentials, and namespace used for all subsequent commands.

---

### Q2. Where is kubeconfig stored?

* Default: `~/.kube/config`
* Can override using `KUBECONFIG` env variable

---

### Q3. Can kubectl use multiple kubeconfig files?

Yes:

```bash
export KUBECONFIG=file1:file2:file3
```

---

### Q4. How do CI/CD pipelines use kubeconfig?

* Stored as secret (GitHub Actions / Jenkins)
* Injected into runner
* Used to authenticate kubectl

 # What are the main components of a Kubernetes cluster?

- **Control Plane**: Manages cluster state and decisions.
- **Worker Nodes**: Run Pods and provide compute resources.
# What is the role of:

  * API Server
  * etcd
  * Scheduler
  * Controller Manager
  * Kubelet
  * Kube-proxy
  ## 📌 Roles of Key Components

| **Component** | **Role** |
|-----------------|--------------------------------|
| **API Server** | Frontend of the control plane; exposes the Kubernetes API and handles all cluster communication(users, internal components). |
| **etcd** | Distributed key-value store; holds cluster state and configuration data. |
| **Scheduler** | Watches for unscheduled Pods and assigns them to nodes based on resource requirements, constraints, and policies. |
| **Controller Manager** | Runs controllers (e.g., Node, Job, ReplicaSet) that ensure the cluster state matches the desired state.(e.g., if a node dies, it triggers replacements) |
| **Kubelet** | Agent on each node; ensures containers in Pods are running and reports status back to the control plane. |
| **Kube-proxy** | Maintains network rules on nodes; enables service discovery and load balancing for Pods. |
* How does a Pod get scheduled onto a node?
1. **Pod creation request** goes to the API Server.
2. **Scheduler** evaluates available nodes based on CPU/memory, affinity rules, taints/tolerations, and policies.
3. **Scheduler binds Pod** to the chosen node.
4. **Kubelet on that node** pulls container images and starts containers.
5. **Kube-proxy** sets up networking so the Pod can communicate with others. 

# What happens internally when you run `kubectl apply`?
1. **kubectl sends the manifest to the API Server**

   * `kubectl apply -f deployment.yaml` sends the resource definition (YAML/JSON) to the Kubernetes API Server.
   * The API Server is the entry point for all cluster operations.

2. **Authentication**

   * The API Server verifies your identity (certificate, token, OIDC, etc.).
   * Question answered: **"Who are you?"**

3. **Authorization**

   * Kubernetes checks whether your identity is allowed to perform the requested action (typically via RBAC).
   * Question answered: **"Are you allowed to do this?"**

4. **Admission Control**

   * Admission controllers process the request after authentication and authorization but before persistence.

   * **Mutating admission controllers** can modify the object (e.g., inject sidecars, set defaults).
   * **Validating admission controllers** can reject objects that violate policies.

5. **API Server stores desired state in etcd**

   * After passing admission checks, the API Server persists the resource in etcd.
   * etcd becomes the source of truth for the cluster's desired state.

6. **Controllers detect the new desired state**

   * The Controller Manager continuously watches the API Server.
   * For example, the Deployment Controller notices a new Deployment requiring replicas.

7. **Controllers reconcile state**

   * The Deployment Controller creates a ReplicaSet.
   * The ReplicaSet Controller creates Pods.
   * Controllers keep comparing desired state vs actual state and take corrective actions until they match.

8. **Scheduler assigns Pods to Nodes**

   * Newly created Pods are initially unscheduled.
   * The Scheduler selects the most appropriate node and writes the node assignment back to the API Server.

9. **Kubelet observes assigned Pods**

   * The Kubelet running on the selected node watches the API Server.
   * When it sees a Pod assigned to its node, it begins the Pod startup process.

10. **Container Runtime starts containers**

    * Kubelet instructs the container runtime (containerd, CRI-O, etc.) to:

      * Pull images
      * Create containers
      * Start containers
      * Configure networking and volumes

11. **Status is reported back**

    * Kubelet continuously updates Pod status back to the API Server.
    * Controllers continue reconciling if failures occur.

The actual flow is:

kubectl
   ↓
API Server
   ↓
Authentication
   ↓
Authorization
   ↓
Admission Controllers
   ↓
etcd
   ↓
Controller Manager
   ↓
Scheduler
   ↓
API Server (Pod assigned to node)
   ↓
Kubelet on selected node
   ↓
Container Runtime
   ↓
Running Pod

# How does Kubernetes maintain the desired state?
Kubernetes maintains the desired state through reconciliation loops. Controllers continuously watch the cluster state via the API Server, compare the actual state with the desired state stored in etcd, and take corrective actions—such as creating, updating, or deleting resources—until both states match.

 ## Pod:
 * A Pod is the smallest deployable unit in Kubernetes. It encapsulates one or more containers that share the same network namespace, IP address, and storage volumes. Pods are ephemeral and are usually managed by higher-level controllers such as Deployments or StatefulSets, which ensure the desired number of replicas are running. While a Pod can contain multiple containers, most production workloads use a single application container along with optional sidecar containers for logging, monitoring, or service mesh functionality.

## Deployment:
* A Deployment is a higher-level Kubernetes controller used to manage stateless applications. It creates and manages ReplicaSets, which in turn maintain the desired number of Pod replicas. Deployments enable declarative application management, support rolling updates, rollbacks, scaling, and self-healing by replacing failed Pods. During a rolling update, Kubernetes gradually replaces old Pods with new ones while maintaining application availability according to the configured update strategy.

## What is the difference between a Deployment and a ReplicaSet?
* Deployment manages ReplicaSets and provides update/rollback capabilities.
* ReplicaSet only ensures the desired number of Pod replicas exist.

## What are rolling update parameters?
* maxSurge
* maxUnavailable

## Can a Deployment manage Stateful applications?
* Generally no; use a Kubernetes object like a StatefulSet for applications requiring stable identities and persistent storage.

## StatefulSet:
* StatefulSet is a Kubernetes controller used for stateful workloads. It provides stable(நிலையான) Pod identities, persistent(நீடித்த) storage, and ordered(வரிசைப்படுத்தப்பட்ட) deployment and termination. Each Pod gets a unique hostname and its own persistent volume, making StatefulSets suitable for databases and distributed(பரவலாக்கப்பட்ட) systems that require stable identities and data persistence.

## Difference between Deployment and StatefulSet?

| Deployment                      | StatefulSet                    |
| ------------------------------- | ------------------------------ |
| Used for stateless apps         | Used for stateful apps         |
| Pods are interchangeable        | Each Pod has a unique identity |
| Pod names change                | Stable Pod names               |
| Shared/ephemeral storage common | Persistent storage per Pod     |
| No startup/shutdown order       | Ordered startup/shutdown       |

## DaemonSet:
A DaemonSet is a Kubernetes controller that ensures(உறுதி செய்கிறது) a Pod runs on every eligible(தகுதியான) node in the cluster. It is typically used for node-level services such as monitoring, logging, networking, and storage agents. As nodes are added or removed, the DaemonSet automatically maintains the desired Pod placement(அமைவிடத்தை) across the cluster.

## How can you prevent a DaemonSet from running on all nodes?

A: By using:
* nodeSelector
* nodeAffinity
* taints and tolerations

## Services:
* Services provide stable networking and service discovery for Pods in Kubernetes. They offer a fixed IP address and DNS name, allowing applications to communicate reliably even when Pod IPs change. Services can distribute traffic across multiple Pod replicas and expose applications internally or externally using ClusterIP, NodePort, or LoadBalancer types.

## How does a Service find Pods?
* Using label selectors.

# What component implements Service networking?
* kube-proxy (or eBPF-based implementations such as Cilium).
# What is a Headless Service?
**Headless Service:** A Service with clusterIP: None that returns Pod IPs directly via DNS A-records instead of hitting a random pod through a load balancing.
**Flow**
Client
  ↓
DNS Query
  ↓
Returns Pod IPs directly
  ↓
Client connects to specific Pod
**Common use cases**
* Stateful applications (databases, Kafka, ZooKeeper, Elasticsearch)
* Applications that need stable network identities
* Direct Pod-to-Pod communication
* For example, a StatefulSet Pod might be reachable as
  db-0.my-db.default.svc.cluster.local
  db-1.my-db.default.svc.cluster.local
  db-2.my-db.default.svc.cluster.local

# Difference between Service and Ingress?
* Service provides networking to Pods.Works at Layer 4 (TCP/UDP).Exposes a single application.
* Ingress provides Layer 7 (HTTP/HTTPS) routing from outside the cluster to Services.Routes traffic to multiple Services based on host/path rules.Supports TLS termination and URL-based routing.

##  Ingress:
Ingress is a Kubernetes object used to route external HTTP/HTTPS traffic to Services based on host and path rules. It acts as a Layer 7 routing mechanism and can provide features such as TLS termination and virtual hosting. However, an Ingress resource alone does not handle traffic; it requires an Ingress Controller, such as the NGINX Ingress Controller, to watch the resource and configure the underlying proxy or load balancer. Without an Ingress Controller, creating an Ingress resource has no effect.

# How do Init Containers work?
Init Containers are special containers that run before the main application containers start.

**Characteristics**
Run sequentially.
Must complete successfully before the next init container starts.
Main containers do not start until all init containers succeed.
If an init container fails, Kubernetes retries it.

# What are Sidecar Containers?

A Sidecar Container is a helper container that runs alongside the main application container in the same Pod.

**All containers in a Pod share:**
* Network namespace (same IP)
* Storage volumes
* Lifecycle of the Pod
**Common use cases**
* Log collection--> Application-Writes logs-Sidecar reads logs-Sends to logging system
* Monitoring agents
* Service mesh proxies (e.g., istio Envoy)
* Configuration reloaders
* Security proxies

# What happens when a Pod is terminated?
**Pod Termination:** Pod is removed from endpoints, preStop hook runs, SIGTERM is sent, Kubernetes waits for the grace period, then sends SIGKILL(force termination) if the containers have not exited, and finally removes the Pod.
## How can a Pod consume a ConfigMap or Secret?
* As environment variables (env, envFrom)
* As mounted files through volumes

## Where are Secrets stored?
* In etcd. Base64 encoded by default. Optionally encrypted at rest

## Can ConfigMaps be updated without restarting Pods?
* If mounted as a volume, updates can be reflected automatically (with some delay).
* If consumed as environment variables, Pod restart is typically required.

## ConfigMaps and Secrets:
* ConfigMaps and Secrets are Kubernetes objects used to provide configuration data to applications running in Pods. ConfigMaps store non-sensitive configuration, while Secrets store sensitive information such as passwords, tokens, and certificates. They can be injected as environment variables or mounted as files. This allows configuration to be managed independently of application images and improves security, maintainability, and portability.

## Namespaces:
* Namespaces provide logical isolation of resources within a Kubernetes cluster. They are commonly used to separate environments such as development, staging, and production, or to isolate resources between teams and projects. Namespaces also enable RBAC, resource quotas, and policy enforcement. Since resource names are unique only within a namespace, the same resource name can exist in multiple namespaces without conflict.

## Which resources are not namespaced?
**Examples:**
* Nodes
* PersistentVolumes
* Namespaces themselves
* StorageClasses
# Volumes
Kubernetes volumes provide a way for containers in a Pod to access and share data via the filesystem.
# Why Persistent Storage for a Pod.
Normally, Pods are ephemeral — if a Pod dies or is rescheduled, its local data is lost. Persistent storage solves this problem by attaching durable volumes that remain intact even if the Pod is recreated/deleted/rescheduled.
**How It Works**
**PersistentVolume (PV):*** A piece of storage provisioned from the underlying infrastructure (AWS EBS, GCE PD, NFS, CSI drivers, etc.).

**PersistentVolumeClaim (PVC):** A Pod’s request for storage. The PVC binds to a PV that matches its requirements.

**Pod spec:** References the PVC, so when the Pod runs, Kubernetes mounts the persistent storage into the container.
**Note:** Pod needs PVC, and PVC binds to a PV (manually or dynamically created)
**Analogy**
Pod → Application
PVC → Order form (“I want 10Gi storage”)
PV → Warehouse storage slot
Storage backend → Real warehouse building (AWS EBS, NFS, etc.)

# Pod is using a PersistentVolumeClaim (PVC) of 10Gi.After some time, data grows and space becomes insufficient.You want to increase storage without recreating the Pod or losing data.

* If a Pod runs out of space, we can increase the size of its PersistentVolumeClaim if the StorageClass supports volume expansion. We simply update the PVC request (e.g., from 10Gi to 20Gi), and Kubernetes, through the CSI driver, expands the underlying storage volume. In most modern CSI-backed systems like AWS EBS, the expansion happens online without restarting the Pod. If expansion is not supported, we need to create a new larger volume and migrate data manually.

**increase PVC size only if these conditions are met**
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: expandable-storage
provisioner: kubernetes.io/aws-ebs   # Example provisioner (AWS EBS)
parameters:
  type: gp2                          # Storage type (depends on provisioner)
allowVolumeExpansion: true           # Enables volume expansion
reclaimPolicy: Retain                # Retain or Delete after PVC deletion
volumeBindingMode: WaitForFirstConsumer

# A Pod is stuck in Pending because PVC is not bound. How would you troubleshoot?
* Pod stuck → PVC not ready → PV not bound → StorageClass/CSI issue → Cloud provisioning issue

* When a Pod is stuck in Pending due to a PVC not being bound, I first check the Pod events to confirm it is waiting on a volume. Then I inspect the PVC status to see if it is Pending or Failed. Next, I verify the StorageClass exists and is correctly configured with the proper CSI provisioner. I also check whether a matching PersistentVolume exists in static provisioning scenarios. If dynamic provisioning is used, I validate that the CSI driver is running correctly and check events for provisioning errors such as permission issues, zone mismatch, or storage quota limits. Finally, I trace down to the cloud provider level if needed, such as AWS EBS volume creation failures.
**End-to-end troubleshooting flow**
1. kubectl describe pod → check volume error
2. kubectl describe pvc → check binding status
3. kubectl get storageclass → verify SC exists
4. kubectl get pv → check available volumes
5. kubectl get events → find provisioning errors
6. check CSI driver pods (kube-system)
7. check cloud backend (EBS / disk quotas / IAM)
# What is Horizontal Pod Autoscaler (HPA), Vertical Pod Autoscaler (VPA), What is Cluster Autoscaler?
| **Autoscaler**         | **Scope** | **Action** | **Use Case** |
| ---                    | ---       | ---        | ---          |
| **HPA**                | Pods      | Adjusts replica count | Scale web servers under traffic spikes |
| **VPA**                | Pods      | Adjusts CPU/memory requests/limits | Optimize resource usage for ML workloads |
| **Cluster Autoscaler** | Nodes     | Adds/removes nodes | Ensure cluster capacity for workloads |
**Note:** VPA is not part of core Kubernetes by default; it’s an add-on. It can recommend, update, or evict Pods to apply new resource settings.
# How does HPA get metrics?
**Metrics Pipeline:**

1. cAdvisor (inside Kubelet) collects container CPU/memory usage.
2. Kubelet exposes metrics via /metrics/resource.
3. Metrics Server aggregates metrics from all nodes.
4. API Server exposes the Metrics API.
5. HPA controller queries the Metrics API for Pod/Node resource usage.
6. **Supported Metrics:** CPU and memory by default; can extend with Custom Metrics API for application-specific metrics (e.g., request latency, queue length).

# CPU usage spikes every evening. Design an autoscaling strategy.
* To handle predictable evening CPU spikes, I would design a layered autoscaling strategy. At the Pod level, I would use Horizontal Pod Autoscaler based on CPU and ideally custom metrics like RPS or latency using Prometheus. At the cluster level, Cluster Autoscaler would add or remove nodes as required. Since the spike is time-based, I would also introduce scheduled or predictive scaling to pre-warm the system before the evening surge, ensuring we don’t rely only on reactive scaling. Finally, I would tune readiness probes, scaling thresholds, and stabilization windows to avoid cold-start latency and scaling thrashing.

## ⚖️ **Requests** vs **Limits**
- **Requests**: The minimum amount of CPU/memory a container is guaranteed. The scheduler uses requests to decide which node can fit the Pod.
- **Limits**: The maximum amount of CPU/memory a container can use. The kubelet enforces this at runtime.

## 🚨 What Happens When Limits Are Exceeded
- **CPU**: If a container tries to use more CPU than its limit, it is throttled (not killed).
- **Memory**: If a container exceeds its memory limit, it is terminated (OOMKilled). The Pod may restart depending on its restart policy.

## 🏷️ **QoS Classes in Kubernetes = scheduling & eviction priority.**  
Quality of Service (QoS) classes determine how Pods are prioritized under resource pressure:

1. **Guaranteed**  
   - Every container in the Pod has **equal requests and limits** set for CPU and memory.  
   - Pod gets the highest priority and most stable performance.  
   - Example: `requests.cpu = limits.cpu` and `requests.memory = limits.memory`.

2. **Burstable**  
   - At least one container has requests set, but limits are higher (or not equal).  
   - Pod gets medium priority. It can burst above requests up to limits.  
   - Example: `requests.cpu = 500m`, `limits.cpu = 1`.

3. **BestEffort**  
   - No requests or limits defined.  
   - Lowest priority; Pod may be evicted first under resource pressure.  
   - Example: container runs with no resource specifications.
👉 In short: **Guaranteed Pods are safest, Burstable Pods are flexible, BestEffort Pods are expendable.**

# A node is under memory pressure. Which Pods get evicted first?
BestEffort Pods go first, then Burstable, and Guaranteed Pods are the last to be evicted.

# Preemption
Preemption is the process of terminating Pods with lower Priority so that Pods with higher Priority can schedule on Nodes. Eviction is the process of terminating one or more Pods on Nodes.
# Pod disruption
* Pod disruption is the process by which Pods on Nodes are terminated either voluntarily or involuntarily.
* Voluntary disruptions are started intentionally by application owners or cluster administrators. Involuntary disruptions are unintentional and can be triggered by unavoidable issues like Nodes running out of resources, or by accidental deletions.

If you're preparing for a Senior DevOps (especially Kubernetes-focused) interview, **Node Affinity, Pod Affinity/Anti-Affinity, Taints, and Tolerations** are very common topics.

## 1. What is Node Affinity?

Node Affinity controls **which nodes a pod can be scheduled onto** based on node labels.

It's an improved version of `nodeSelector`.

### Example

Node label:


kubectl label nodes worker1 disktype=ssd


Pod:

yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
  containers:
  - name: nginx
    image: nginx


### Interview Question

**Q: Difference between nodeSelector and nodeAffinity?**

**Answer:**

| nodeSelector              | nodeAffinity                       |
| ------------------------- | ---------------------------------- |
| Simple key-value matching | More expressive                    |
| Supports exact match only | Supports In, NotIn, Exists, Gt, Lt |
| No preference rules       | Supports preferred scheduling      |
| Older approach            | Recommended approach               |

---

## 2. What is Pod Affinity?

Pod Affinity schedules a pod **close to other pods**.

### Use Case

Suppose:

* Application pod
* Redis pod

You want application pods to run in the same zone as Redis for low latency.

Example:

yaml
affinity:
  podAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchExpressions:
        - key: app
          operator: In
          values:
          - redis
      topologyKey: topology.kubernetes.io/zone


### Interview Question

**Q: Why use Pod Affinity?**

**Answer:**

* Reduce network latency
* Improve application performance
* Keep tightly coupled services together

---

## 3. What is Pod Anti-Affinity?

Pod Anti-Affinity ensures pods are **not scheduled together**.

### Example

Distribute replicas across nodes:

yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels:
          app: nginx
      topologyKey: kubernetes.io/hostname


### Result

Instead of:


Node1 -> nginx-1
Node1 -> nginx-2
Node1 -> nginx-3


You get:


Node1 -> nginx-1
Node2 -> nginx-2
Node3 -> nginx-3


### Interview Question

**Q: Why is Pod Anti-Affinity important?**

**Answer:**

It improves High Availability.

If one node fails, all replicas are not lost.

---

## 4. What are Taints and Tolerations?

Think of them as the opposite of Affinity.

### Affinity

Pods say:

> "I want to run on this node."

### Taints

Nodes say:

> "Do not schedule pods here unless they tolerate me."

---

### Add a Taint


kubectl taint nodes worker1 dedicated=database:NoSchedule


Node becomes:


dedicated=database:NoSchedule


Now normal pods cannot run there.

---

### Add Toleration

yaml
tolerations:
- key: "dedicated"
  operator: "Equal"
  value: "database"
  effect: "NoSchedule"


Now pod can be scheduled.

---

## 5. Taint Effects

### NoSchedule


New pods cannot be scheduled.
Existing pods remain.


### PreferNoSchedule


Scheduler tries to avoid node.
Not a hard restriction.


### NoExecute


New pods blocked.
Existing non-tolerating pods evicted.


Example:


kubectl taint node worker1 maintenance=true:NoExecute


Pods without toleration are evicted.

---

## 6. Affinity vs Taints & Tolerations

| Affinity                       | Taints & Tolerations    |
| ------------------------------ | ----------------------- |
| Pod-driven                     | Node-driven             |
| Attraction                     | Repulsion               |
| Pod chooses node               | Node rejects pod        |
| Used for placement preferences | Used for node isolation |

---

## 7. Senior-Level Interview Question

### Q: Can a pod have both Node Affinity and Toleration?

**Answer: Yes.**

Example:

yaml
spec:
  tolerations:
  - key: dedicated
    value: database
    effect: NoSchedule

  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: dedicated
            operator: In
            values:
            - database


Explanation:

1. Toleration allows the pod to enter the tainted node.
2. Node Affinity ensures it actually chooses database nodes.
3. Together they provide strong workload isolation.

---

## 8. Frequently Asked Senior DevOps Interview Questions

### Q1. Does toleration guarantee scheduling onto a tainted node?

**Answer:** No.

Toleration only permits scheduling. The scheduler may still choose another eligible node.

---

### Q2. What happens if a node affinity rule cannot be satisfied?

**Answer:** The pod remains in **Pending** state.

---

### Q3. Difference between `requiredDuringSchedulingIgnoredDuringExecution` and `preferredDuringSchedulingIgnoredDuringExecution`?

**Answer:**

* `required...` = mandatory rule
* `preferred...` = soft preference

If preferred cannot be satisfied, the pod is still scheduled elsewhere.

---

### Q4. What does "IgnoredDuringExecution" mean?

**Answer:**

After the pod is running, if the node label changes, Kubernetes does not evict the pod automatically.

---

### Q5. How do you dedicate nodes for databases?

**Answer:**

A common production pattern:

1. Label nodes:


kubectl label node worker1 role=database


2. Taint nodes:


kubectl taint node worker1 role=database:NoSchedule


3. Add:

   * Node Affinity
   * Toleration

to database pods.

This ensures only database workloads run on those nodes.

# ## Kubernetes ResourceQuota

### What is ResourceQuota?

A **ResourceQuota** is a Kubernetes object that limits the total amount of resources that can be consumed within a namespace.

It prevents a team, application, or user from consuming all cluster resources.

## Why Use ResourceQuota?

Imagine a cluster with multiple teams:

* Team A
* Team B
* Team C

Without quotas, Team A could accidentally deploy many pods and consume all CPU and memory.

ResourceQuota ensures fair resource allocation.

## Example ResourceQuota

yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi


### Meaning

The entire namespace cannot exceed:

* CPU requests: 10 cores
* Memory requests: 20 GiB
* CPU limits: 20 cores
* Memory limits: 40 GiB

## Limit Number of Objects

You can also limit Kubernetes resources.

yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: object-quota
spec:
  hard:
    pods: "50"
    services: "10"
    secrets: "100"
    configmaps: "50"
    persistentvolumeclaims: "20"

### Result

Namespace cannot create:

* More than 50 pods
* More than 10 services
* More than 20 PVCs

## Check Quotas

View quota:

kubectl get resourcequota

Details:

kubectl describe resourcequota

Example output:

Resource     Used    Hard
--------     ----    ----
pods         25      50
cpu          6       10
memory       12Gi    20Gi


## What Happens When Quota Is Exceeded?

Suppose quota allows:

CPU Requests = 10

Current usage:

9 CPU

A new deployment requests:

2 CPU

Kubernetes rejects it.

Example error:

exceeded quota:
requested: requests.cpu=2
used: requests.cpu=9
limited: requests.cpu=10

## ResourceQuota vs LimitRange

This is a very common interview question.

| ResourceQuota              | LimitRange                        |
| -------------------------- | --------------------------------- |
| Namespace-level control    | Pod/container-level control       |
| Limits total consumption   | Sets min/max/default values       |
| Prevents namespace overuse | Prevents bad resource definitions |

### Example LimitRange

yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: memory-limit
spec:
  limits:
  - type: Container
    default:
      memory: 512Mi
      cpu: 500m
    defaultRequest:
      memory: 256Mi
      cpu: 250m


If developers don't specify resources, defaults are applied.

## Production Example

Namespace:

team-a

ResourceQuota:

CPU Requests = 20
Memory Requests = 40Gi
Pods = 100

LimitRange:

Default CPU = 500m
Default Memory = 512Mi

Benefits:

* Prevents resource starvation
* Enforces standards
* Improves cluster stability

### Q1. Can ResourceQuota work without resource requests and limits?

**Answer:**
Yes, but if quotas are set on `requests.cpu`, `requests.memory`, `limits.cpu`, or `limits.memory`, users must specify those values (or get them via a LimitRange). Otherwise pod creation may be rejected.

### Q2. Does ResourceQuota apply cluster-wide?

**Answer:**
No.

ResourceQuota is **namespace-scoped**.

Each namespace can have different quotas.

### Q3. How do ResourceQuota and LimitRange work together?

**Answer:**

1. LimitRange provides default/min/max values.
2. ResourceQuota controls total namespace consumption.

This is a common multi-tenant cluster design.

### Q4. Can ResourceQuota limit storage?

**Answer:** Yes.

Example:

yaml
spec:
  hard:
    requests.storage: 500Gi
    persistentvolumeclaims: "20"

This limits both total requested storage and the number of PVCs.

### Q5. How is ResourceQuota enforced?

**Answer:**

The Kubernetes API server checks quota usage during object creation or updates. If the action would exceed the quota, the request is denied.

## Interview One-Liner

**ResourceQuota controls the total resources and object counts a namespace can consume, while LimitRange controls resource settings for individual pods or containers.**

# RBAC explained.
* RBAC (Role-Based Access Control) in Kubernetes is a security mechanism that controls access to cluster resources by defining which users, groups, or service accounts can perform specific actions (verbs) on specific resources within a namespace or across the cluster.

* Who?        → User / Group / ServiceAccount
* Can do what?→ Verbs (get, list, create, delete, update)
* On what?    → Resources (pods, deployments, secrets)
* RBAC = “What are you allowed to do?”
# Difference between Role and ClusterRole.
**Role:** Namespace-scoped; grants permissions only within a specific namespace.
**ClusterRole:** Cluster-scoped; can grant permissions across all namespaces or for cluster-level resources (like nodes).

# ServiceAccount vs User.
**ServiceAccount:** Used by Pods/workloads to authenticate to the API server.
**User:** Represents a human operator or external identity (via certificates, OIDC, LDAP, etc.).
# How do Secrets work?
* Secrets store sensitive data (passwords, tokens, certs) in base64-encoded form.
* Mounted into Pods as environment variables or volumes.
* Must be protected with RBAC and encrypted at rest.

**Encryption at rest flow**
(kubectl → API Server → Encryption Provider → etcd (encrypted data)). API Server encrypts before writing to etcd,decrypts when reading.

apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aesgcm: or kms
          keys:
            - name: key1
              secret: <BASE64_ENCODED_32_BYTE_KEY>
      - identity: {}
  **Enable it in kube-apiserver**
* Edit static pod manifest:/etc/kubernetes/manifests/kube-apiserver.yaml
* Add: --encryption-provider-config=/etc/kubernetes/encryption-config.yaml

# What is Pod Security Admission?
* Pod Security Admission (PSA) is a built-in Kubernetes admission controller that enforces security standards for Pods at namespace level.
* It replaces the old Pod Security Policies (PSP) which were deprecated.
* PSA = “what kind of Pod is allowed to run in a namespace”
**It enforces rules around:**
1. Running as root or non-root
2. Privileged containers
3. HostPath usage
4. Linux capabilities
5. Seccomp profiles
6. Privilege escalation
**PSA works (flow)**
kubectl apply Pod
        ↓
API Server
        ↓
Pod Security Admission (checks policy)
        ↓
Allow / Deny / Warn
        ↓
etcd

**PSA has 3 predefined levels:**

1. Privileged (least secure)
* No restrictions
* Full Linux capabilities
* Allows root, host access
* Used for: system components, CNI, monitoring agents

2. Baseline (recommended default)

**Blocks risky behaviors but allows most apps:**

* No privileged containers
* No host network/host PID (in most cases)
* Prevents known unsafe configs
* Used for: general applications

3. Restricted (most secure)

**Strictest mode:**
* Must run as non-root
* Must drop capabilities
* Requires seccomp profile
* No privilege escalation
* Used for: production workloads (high security)

apiVersion: v1
kind: Namespace
metadata:
  name: secure-ns
  labels:
    pod-security.kubernetes.io/enforce: restricted

# How would you secure a production cluster?
1. Least privilege RBAC: Assign minimal rights, avoid wildcard permissions.
2. Network policies: Restrict Pod-to-Pod communication.
3. TLS everywhere: Encrypt API traffic.
4. Audit logging: Track API calls.
5. Node hardening: Limit privileged Pods, use taints/tolerations.
6. Regular patching: Keep Kubernetes and dependencies updated.

# How would you prevent containers from running as root?
Prevent root containers using runAsNonRoot, Pod Security Admission, and policy engines like Gatekeeper or Kyverno, combined with strict securityCon settings.

# How do you rotate certificates?
Kubernetes uses TLS certificates for:

API server
kubelet
controller manager
etcd
service accounts

* Certificates are rotated either automatically (kubelet, service accounts) or manually using kubeadm for control-plane components. In managed clusters, the cloud provider handles most certificate lifecycle management.

# How do you manage secrets securely?
* Secure secret management involves enabling encryption at rest for etcd, restricting access using RBAC, and ideally integrating external secret management systems like Vault or cloud secret managers using CSI drivers or external secret operators. Secrets should be mounted at runtime rather than baked into images or environment variables.
# A node dies unexpectedly. Explain everything that happens from failure detection until workload recovery.
To tests understanding of the **Node Controller**, **kubelet**, **scheduler**, and **reconciliation loops**.

Node-1
 ├─ Pod A
 ├─ Pod B
 └─ Pod C

Deployment replicas = 3

Suddenly, **Node-1 crashes** (power failure, kernel panic, network isolation, VM termination, etc.).

* When a node dies, its kubelet stops sending heartbeats. The Node Controller detects the missing heartbeats and marks the node as NotReady. Pods on that node are eventually considered lost and are evicted/deleted from the cluster state. The Deployment/ReplicaSet (or other workload) controllers notice that the actual number of running Pods is lower than the desired state stored in etcd and create replacement Pods. The Scheduler assigns the new Pods to healthy nodes, and the kubelets on those nodes start the containers through the container runtime. Service endpoints are updated to remove failed Pods and add healthy replacements, and Kubernetes returns the cluster to the desired state through its reconciliation loop.

If Pods use network-attached persistent storage (such as EBS, Persistent Disk, Azure Disk, or other CSI-backed volumes), Kubernetes can detach the volume from the failed node and attach it to the new node before starting the replacement Pod. However, with node-local storage such as emptyDir, hostPath, or local Persistent Volumes, data may become unavailable or be permanently lost when the node fails.

# You have a database cluster running in Kubernetes. Which workload type would you choose and why?
* StatefulSet because they need stable identities, ordered scaling, and persistent storage.
* For production, I would use a Kubernetes Operator (like the Zalando Postgres Operator or the Crunchy Data Operator).
**StatefulSets** give you the primitives (stable identity, persistent storage, ordered scaling), but they don’t encode the operational intelligence that a real database cluster needs. That’s where **Operators** shine.  

## 🚀 Why Operators Are Better for Databases
- **Operational logic encoded**: Operators know how to handle database-specific tasks like failover, backups, replication, and schema upgrades.
- **Custom controllers**: They extend Kubernetes with CRDs (Custom Resource Definitions) that represent higher-level database concepts (e.g., `PostgresCluster`).
- **Automation**: Instead of manual intervention, Operators automate day‑2 operations (scaling, patching, recovery).
- **Resilience**: They can detect failures and trigger safe recovery workflows that StatefulSets alone cannot.

## 📌 Examples
- **Zalando Postgres Operator** → Automates PostgreSQL clusters with features like automated failover, backups, and scaling.
- **Crunchy Data Operator** → Enterprise-grade Postgres management with monitoring, HA, and security baked in.
- **MongoDB Operator** → Handles replica sets, sharding, and upgrades.
- **Redis Operator** → Automates Redis failover and cluster management.

## 🧩 The Relationship
- **StatefulSet** = building block (identity + storage).
- **Operator** = brain (operational knowledge + automation).
- Together, they provide a production-ready database cluster that is both **stable** and 
**self-healing**.

# What is CNI?
* CNI (Container Network Interface) is the networking layer that Kubernetes uses to assign IP addresses and connect Pods to the cluster network. In Amazon EKS, the default CNI is AWS VPC CNI, which assigns Pods real IP addresses from the VPC using ENIs and secondary IP addresses. This allows Pods to communicate directly within the VPC without requiring an overlay network and provides high-performance, native AWS networking.

# How does AWS VPC CNI differ from Calico or Flannel?

* AWS VPC CNI assigns Pods real VPC IP addresses using ENIs and secondary IPs.
    AWS VPC -->Node ENI -->Secondary IPs--> Assigned to Pods
* Flannel typically creates an overlay network and encapsulates traffic between nodes.
* Calico can operate with overlays or pure routing and also provides advanced network policies.
* Traditional overlay networking : Pod A (10.244.1.5) -->Overlay Network-->Pod B (10.244.2.8)

# EKS upgrade
* We had an EKS cluster running Kubernetes 1.32 with around 100 microservices. AWS announced the end of support for that version, so we planned an upgrade to 1.33.

* The first step was assessing compatibility. We used Kubent and Kubernetes deprecation reports to identify deprecated APIs and updated manifests and Helm charts accordingly. We also reviewed the AWS EKS compatibility matrix for CoreDNS, VPC CNI, EBS CSI Driver, and kube-proxy.

* Before making any changes, we took backups using Velero and ensured all infrastructure and application manifests were available in Git repositories.

* We then upgraded the EKS control plane from 1.32 to 1.33. Since EKS separates the control plane and worker nodes, workloads continued running during the control plane upgrade.

* Next, we created a new managed node group running Kubernetes 1.33. Before workload migration, we reviewed PodDisruptionBudgets and scaled critical single-replica services where required to avoid downtime during node draining.

* We migrated workloads using a blue-green node group approach. Old nodes were cordoned and drained using kubectl drain --ignore-daemonsets, allowing workloads to be rescheduled onto the new node group. We carefully monitored ingress traffic, application health checks, logs, metrics, and Elastic monitoring agents throughout the process.

* After validating that all workloads were healthy on the new nodes, we removed the old node group and performed final validation of application functionality, cluster health, monitoring, and logging.

* This approach minimized risk because we always had a rollback path through the old node group until validation was completed.

**Short Answer:**
I follow a blue-green node group upgrade strategy. First I check deprecated APIs using Kubent/Pluto, validate addon compatibility from the EKS compatibility matrix, back up cluster resources, upgrade the control plane, create a new node group, migrate workloads using cordon and drain while respecting PDBs, validate application health and monitoring, and only then decommission the old nodes. This provides near-zero downtime and an easy rollback path for worker nodes.

# Why use a new node group instead of in-place node upgrades?

* I prefer the blue-green approach over in-place upgrades. In-place upgrades directly modify existing nodes, making rollback very difficult and increasing operational risk.

* With a new node group, I can verify the node configuration, AMI, Kubernetes version, networking, storage, monitoring agents, and workload scheduling before decommissioning the old nodes.

* If any issues arise, reverting to the previous state is easy since the old node group remains untouched; I can isolate the new nodes and shift workloads back to the old node group.
**Keywords:**
* Blue-Green migration
* Easy rollback
* Reduced risk
* Validation before cutover
* No impact on existing workloads

# How do you handle single replica applications during node draining?
* Single-replica workloads are risky because draining the node will stop the only running pod.
* Before initiating an upgrade, I identify deployments that have only one replica: `kubectl get deploy -A`.
* For critical applications, I temporarily increase the replica count to more than one and verify that readiness probes are functioning correctly.
* If scaling up is not possible due to licensing or usage limits, I schedule a maintenance window and inform the relevant stakeholders about the expected restart.
* I also check anti-affinity rules and resource availability to ensure that a second pod can be scheduled on another node.

# What if a PDB blocks the drain operation?
* During node draining, Kubernetes respects PodDisruptionBudgets. If the PDB does not allow pod eviction, drain will fail.
* First I identify the blocking PDB: kubectl get pdb -A
* Then I evaluate whether the application can tolerate disruption.
* If permissible, I temporarily modify the PDB by reducing minAvailable or increasing replicas, perform the drain operation, and then restore the original configuration.
* I avoid using force deletion unless it is an emergency because it bypasses Kubernetes safety mechanisms.
Ex: minAvailable: 100% Temporarily change: minAvailable: 1 or kubectl scale deploy app --replicas=3

### What is RBAC?RBAC (Role-Based Access Control)

RBAC controls **who can perform which actions on Kubernetes resources**.

Without RBAC, any authenticated user could potentially access cluster resources.

### Key Components

#### Role

Namespace-scoped permissions.

**Example:**

apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get","list","watch"]

#### ClusterRole

Cluster-wide permissions.

**Example:**

kind: ClusterRole
metadata:
  name: read-nodes

**Can access:**

* Nodes
* StorageClasses
* Namespaces
* Cluster-wide resources

#### RoleBinding

Assigns a Role to a user, group, or service account.

kind: RoleBinding

#### ClusterRoleBinding

Assigns ClusterRole cluster-wide.

kind: ClusterRoleBinding

### Short Answer

> In production, I follow the principle of least privilege. Developers receive namespace-specific access through Roles and RoleBindings, while platform administrators receive ClusterRoles only when necessary. I regularly audit permissions and avoid granting cluster-admin access broadly.

### Commands

**Check permissions:**
kubectl auth can-i create pods

**Check another user:**
kubectl auth can-i delete deployments --as=user1

### What is a Service Account?
A Service Account provides an identity for applications running inside Kubernetes.

**Think:**
* User → Human
* Service Account → Pod/Application

### Why Needed?
Suppose a pod wants to:

* Read ConfigMaps
* Access Secrets
* Communicate with Kubernetes API

The pod needs an identity.
**Example:**

apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
**Deployment:**
spec:
  serviceAccountName: app-sa

### Real Production Example

A monitoring application needs to read pods and nodes.

Create:

* Service Account
* ClusterRole
* ClusterRoleBinding

Grant only required permissions.

### AWS EKS Example (Very Important)

Using **IAM Roles for Service Accounts (IRSA)**.

**Example:**
Pod -->Service Account-->IAM Role-->AWS S3 / DynamoDB / Secrets Manager

Instead of storing AWS keys inside containers.
### Short Answer
> In EKS, I use IRSA instead of static AWS credentials. The pod assumes an IAM role through its Kubernetes Service Account, which improves security and eliminates long-lived AWS access keys.

### What are Network Policies?

* By default, pods can communicate with each other freely.
* Network Policies allow you to restrict traffic.

Think of them as Kubernetes firewalls.

### Example Environment
frontend
    |
    v
backend
    |
    v
database

**Desired:**
frontend → backend ✓
backend → database ✓
frontend → database ✗

Network Policies enforce this.
### Example
Allow traffic only from frontend.

apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
spec:
  podSelector:  # selected pods allowed in this namespace
    matchLabels:
      app: backend
  policyTypes:
  - ingress

  ingress: # incoming traffic
  - from:
    - podSelector:
        matchLabels:
          app: frontend

### Egress Example
Allow outbound traffic only to DNS.

policyTypes:
- Egress

**Useful for:**
* PCI
* Banking
* Security compliance

**Q: Are Network Policies enabled by default in EKS?**

> Kubernetes supports Network Policies, but enforcement requires a CNI that supports them. In EKS, the Amazon VPC CNI can enforce Network Policies when the feature is enabled. Other CNIs such as Calico are also commonly used for advanced policy enforcement.

# Application is accessible within the cluster but not externally. How would you troubleshoot?
* Since the application is reachable internally, I would start from the ingress layer and work backward. I would verify Pod health, Service endpoints, Ingress configuration, Ingress controller logs, Load Balancer status, DNS resolution, Network Policies, and cloud firewall/security group rules. My goal would be to identify the exact hop where traffic stops: DNS → Load Balancer → Ingress → Service → Pod. This systematic approach prevents guesswork and helps isolate the issue quickly in production.

### Q: Developer needs access only to pods in namespace dev.

> Create a Role with pod permissions and bind it using a RoleBinding in the dev namespace.

### Q: Application needs access to S3.

> Use IRSA. Create an IAM role, associate it with a Kubernetes Service Account, and attach the Service Account to the deployment.
* The easiest way to create the IAM role and service account simultaneously is using eksctl.

eksctl create iamserviceaccount \
  --name s3-reader \
  --namespace default \
  --cluster prod-cluster \
  --attach-policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess \
  --approve \
  --override-existing-serviceaccounts   

* If not using eksctl, you must manually create the IAM role with a specific trust policy and annotate the Kubernetes service account.

apiVersion: v1
kind: ServiceAccount
metadata:
  name: s3-app-sa
  namespace: default
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::<ACCOUNT_ID>:role/S3AccessRole   
### Q: Frontend should not directly access database pods.

> Implement a Network Policy allowing only backend pods to communicate with database pods.

### RBAC
Controls **who can do what**.

**Components:**
* Role
* ClusterRole
* RoleBinding
* ClusterRoleBinding

### Service Account
Provides **identity for pods**.

**In EKS:**
* Use IRSA
* Avoid AWS access keys

### Network Policy
Controls **pod-to-pod traffic**.

**Use for:**
* Segmentation
* Zero Trust networking
* Compliance requirements

## A pod in namespace `payments` needs to access S3 but should not talk to pods in namespace `analytics`. How would you secure it?"

* I would use a dedicated Service Account with IRSA for S3 access, and Network Policies to restrict communication so the payments namespace can only reach approved services.

# How do you roll back an EKS upgrade?
**Control Plane**
* EKS control plane upgrades are not reversible. AWS does not support downgrading Kubernetes versions.
* Since rollback is not possible for the control plane, preparation is critical. We validate APIs, addons, applications, and compatibility before upgrading.
**Worker Nodes Rollback**
* For worker nodes, rollback is straightforward if using a blue-green node group approach.
* We keep the old node group available until validation completes.
* If issues occur:
    1. Cordon new nodes
    2. Drain new nodes
    3. Reschedule workloads back to old nodes
    4. Delete the new node group

# How do you check deprecated APIs before an upgrade?
* Before upgrading, I run Kubent and Pluto to identify deprecated API versions and compare findings against Kubernetes release notes.

**For example:**
    * apps/v1beta1
    * extensions/v1beta1
    * networking.k8s.io/v1beta1
    Any deprecated manifests are updated before upgrading the cluster.

# What is the correct upgrade order?
* Review release notes.
* Check deprecated APIs.
* Verify add-on compatibility matrix.
* Backup cluster resources.
* Upgrade EKS Control Plane.
* Upgrade Managed Node Groups.
* Upgrade EKS Add-ons:
    VPC CNI
    CoreDNS
    kube-proxy
    EBS CSI Driver
* Validate workloads.
* Remove old nodes.
**Quick Memory Trick**: Control Plane → Nodes → Add-ons → Validation

# How do you upgrade EKS with zero downtime?
Zero downtime is achieved through rolling migration and proper workload design.
* Ensure deployments have more than one pods.
* Verify readiness probes
* Verify PDB --> minAvailable: 1
* Create new node group.
* Cordon old node. --> kubectl cordon node-name
* Drain old node. --> kubectl drain node-name --ignore-daemonsets . Pods move to new nodes.
* Monitor: Ingress ,ALB, Logs, Metrics, Elastic agents,Prometheus, Grafana
* Delete old node group only after validation.

# How do you check the EKS compatibility matrix?
Before upgrading, I always review the AWS EKS compatibility matrix to verify supported versions of CoreDNS, kube-proxy, VPC CNI, and CSI Driver for the target Kubernetes version.

**Useful commands:**
* Check cluster version
    aws eks describe-cluster \
    --name prod-cluster \
    --query cluster.version
* Check addon versions
    aws eks describe-addon \
    --cluster-name prod-cluster \
    --addon-name coredns
* List compatible addon versions
    aws eks describe-addon-versions \
    --addon-name coredns \
    --kubernetes-version 1.33
* You should also review the official AWS EKS documentation.

