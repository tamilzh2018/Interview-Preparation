## Kubespray: Zero to Hero — How to setup your Kubernetes Cluster from scratch, Scale up and scaling down with Kubespray.Rancher to manage our Kubernetes cluster

Kubespray is great mixture of Ansible and Kubernetes. With Kubespray you can create fully customized kubernetes cluster in your Bare metal in minutes.

What is Kubespray does is basically running Ansible scripts on your Servers (aka Kubernetes Nodes) for install & configure your Kubernetes cluster. Instead of you’re dealing with a lot of commands & errors with kubeadm you just run some playbooks.

**Before Starting**
On this article we will create our own Kubernetes cluster with Ubuntu v22.04 (1 master, 1 worker node).

**Important Note**

* Python for managing virtual environment (alternatively you can also use Dockerized version but on this you will require Docker on your local).
* ssh-keygen for creating a key & accessing the servers.
* kubectl for interact with our cluster.
* git for downloading Kubespray (optional, you can also download as ZIP)
* Network Requirements Internal for All TCP, UDP, ICMP should be allowed in Kubernetes instances for the traffic between them.
* Network Requirements External for SSH port 22 and 6443 port should be allowed from your local to All Kubernetes instance subnet.

# How to Setup Kubernetes Cluster?
**Preparing the Kubernetes Nodes**

1. First we need to create a SSH Key for ansible. Ansible uses ssh connection to connect your servers & run the playbooks. With this command we can generate our SSH Key: ssh-keygen -C kubespray -f kubespray-ssh-key
2. After SSH Key generated you will see 2 files (kubespray-ssh-key, kubespray-ssh-key.pub) created under ssh_key folder.
3. Downloading Kubespray
* Let’s create a virtual Python environment to not break the System packages (if python3 throws error, try replacing with python):

> python3 -m venv venv
> source venv/bin/activate
> git clone https://github.com/kubernetes-sigs/kubespray.git
> cd kubespray
> git checkout release-2.29

4. Next step is installing dependencies for Ansible to run the Kubespray playbooks (run this command in kubespray folder):
> pip install -r requirements.txt
> Right now, we successfully downloaded Kubespray and prepared for execution. Only missing part is configuring the Kubespray.

**Configuring Kubespray**
Kubespray uses folder called inventory for managing resources and storing configurations. To start we can navigate the inside of the inventory folder and duplicate sample folder and rename as you like (I renamed as k8s-medium)

1. Inside of the folder we have these items:
> inventory.ini
> (folder) group_vars/all
> (folder) group_vars/k8s_cluster

With inventory.ini we will add our configurations for our servers such as IP, node labels, roles, etc.
2. all folder contains settings for Infra level settings such as AWS, Azure settings or configurations for if it’s air-gapped environment ,etc.
3. k8s_cluster folder contains settings for configuring kubernetes itself like CNI, CSI, Addons, etc.
4. Let’s edit our inventory.ini file:

[all]
master  ansible_host=public-ip or private  ip=private-ip  node_labels="{'kubernetes.io/role': 'master'}"
worker1 ansible_host=public-ip or private ip=private-ip node_labels="{'kubernetes.io/role': 'worker'}"

# ## configure a bastion host if your nodes are not directly reachable
# [bastion]
# bastion ansible_host=x.x.x.x ansible_user=some_user

[kube_control_plane]
master

[etcd]
master

[kube_node]
worker1

[k8s_cluster:children]
kube_control_plane
kube_node

**In here this is what we configured:**

* [all] section we defined our Nodes with their names. ansible_host parameter is for SSH IP to the machines. ip parameter is used by Kubernetes for internal traffic. node_labels for labeling my nodes with their roles for easy understanding.
* In here my ansible_host and ip parameter are having the same IP because I’m working on my local.
* If your instances are not in your local, you need to specify ansible_host parameter with the public IP’s of the servers, and make sure you can reach the 22 port of the instance from your local.
* [bastion] section is for if your nodes cannot accessible directly and you need to connect some bridge before. It’s commented out on my config.
* [kube_control_plane]section for installing the “Control Plane” (API Server, Scheduler, Controller Manager) to master node.
* [etcd] section for installing the etcd database on the master node.
* [kube_node] section for determining which nodes are worker for run your actual Kubernetes apps. Which is worker1 on my end.
* After configuring inventory.ini we also needed to change one more setting for accessing the cluster from our local.
* To do that navigate group_vars/k8s_cluster/k8s-cluster.yaml and comment out & set as true this setting : kubeconfig_localhost
* With this it will export the secrets to our local after everything completed.

# Let’s Create our Kubernetes Cluster
* Since we completed all previous steps, we can execute the Kubespray to install our Kubernetes.
* To do that we can execute command below inside of the kubespray folder.
  ansible-playbook -i inventory/k8s-medium/inventory.ini -u kubespray -b --private-key=../ssh_key/kubespray-ssh-key cluster.yml

* What this command does are, uses Ansible to deploy a Kubernetes cluster by logging into remote servers as the user kubespray via a specific SSH key, gaining root privileges, and executing the installation steps defined in the cluster.yml playbook using the provided inventory file.
* When you executed that command Kubespray will start to configure & deploy your cluster to the servers. It may take 10–20 min depending your connection, and you can track the status from the terminal.

**When It’s completed you will see output:**
* Kubespray completed output and artifacts are exported under kubespray/inventory/k8s-medium/artifacts/
* We can use this to connect our kubernetes cluster. To do that we can edit our kubeconfig for kubectl with this command:

  export KUBECONFIG=$(pwd)/inventory/k8s-medium/artifacts/admin.conf

* Execute kubectl get nodes to confirm our cluster are ready.
  kubectl get nodes 

* Congrats! We successfully setup a Kubernetes Cluster with 2 Ubuntu Instances.

# But what if I need more / less node to my current installation?
Kubespray has a solution for that! We can easily add / remove nodes from our clusters.

# Add new node to Kubernetes cluster with Kubespray
Let’s launch a new server.

* After it’s launched get the IP of the new Node and add it to inventory.ini file:

[all]
master ansible_host=192.168.64.9 ip=192.168.64.9 node_labels="{'kubernetes.io/role': 'master'}"
worker1 ansible_host=192.168.64.10 ip=192.168.64.10 node_labels="{'kubernetes.io/role': 'worker'}"
worker2 ansible_host=192.168.64.11 ip=192.168.64.11 node_labels="{'kubernetes.io/role': 'worker-2'}"

[kube_control_plane]
master

[etcd]
master

[kube_node]
worker1
worker2

[k8s_cluster:children]
kube_control_plane
kube_node

* With this, we configured our new node as worker2 and add it to kube_node . Instead of running all cluster.yaml again right now we will execute scale.yaml

  ansible-playbook -i inventory/k8s-medium/inventory.ini -u kubespray -b --private-key=../ssh_key/kubespray-ssh-key scale.yml

* This command will scale-up our clusters with the new node automatically.

# Remove node from Kubernetes cluster with Kubespray

* For removing a node from your cluster (scaling-down) we can use node-remove.yaml
* First we need to make sure our Node is empty and ready for unregister from cluster. For that we can execute this command:
* Kubespray will also drain the node for you, but I prefer the drain by myself to control the progress.

  kubectl drain <node-name> --ignore-daemonsets

* With that we will move existed pods to new nodes and deny new pods. --ignore-daemonsets is required parameter for deamonsets, without this flag command will fail if you have DaemonSet in your cluster.
* If you faced with an error about local storage it means one of your pods using Host Storage with emptyDir setting. Make sure it’s safe to remove the data and execute the same command with additional --delete-emptydir-data flag.
* After node drained, we can run Kubespray playbook to deregister the node from the cluster. To do that we need to run remove-node.yml with extra -e "node=worker2" parameter.

  ansible-playbook -i inventory/k8s-medium/inventory.ini -u kubespray -b --private-key=../ssh_key/kubespray-ssh-key remove-node.yml -e "node=worker2"

* While it’s playing it will ask confirmation from you, type yes .
* After the playbook, you can safely delete the Ubuntu machine with multipass delete worker2

# Installing Rancher to manage our Kubernetes cluster.

* Rancher can be installed by running a single Docker container.

  docker run --name rancher-server -d --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher:v2.5.7

* This command will install Rancher using the self-signed certificate that it generates. This is suitable in development or testing environments.

* Let’s see if our Rancher container is up and running.
* docker ps
CONTAINER ID   IMAGE                    COMMAND           CREATED              STATUS              PORTS                                                                      NAMES
f694ff60aeb4   rancher/rancher:v2.5.7   "entrypoint.sh"   About a minute ago   Up About a minute   0.0.0.0:80->80/tcp, :::80->80/tcp, 0.0.0.0:443->443/tcp, :::443->443/tcp   rancher-server

* Set a new password and continue to Rancher’s main page.
* To manage our cluster that we just created, click on Add Cluster > Other Cluster, then type in our cluster name mycluster and click Create.
* So now our newly added cluster is in the pending state.

* In order to register our cluster to Rancher we need to install the Rancher agent on the master node. Register our cluster with the following command on the master node:

 curl --insecure -sfL https://192.168.10.30:443/v3/import/9vnp422wg9c48d8n6hfr5q2pkzcdtq57twfmcmlsb56bc8lzr9dwdq_c-jdxph.yaml | kubectl apply -f -

* This command uses curl and kubectl apply to fetch a yaml file from our Rancher server and apply it to our Kubernetes cluster.

* We can see the Rancher agent pod is running in our cluster.

  kubectl get pods -n cattle-system
NAME                                    READY   STATUS    RESTARTS   AGE
cattle-cluster-agent-5977676ff4-r9qv9   1/1     Running   0          10m

Now return to the browser we can see that the newly added cluster has transitioned to Active state.

### Recommended Upgrade Sequence
For a **Kubespray 2.29**, **Kubernetes 1.30**, **stacked etcd**, **Calico**, **5 control planes + 14 workers** cluster, you **cannot safely jump directly from 1.30 to 1.33**.

* Kubernetes upgrades must generally be performed **one minor version at a time**:
* You should verify that your Kubespray version supports each target Kubernetes version. Kubespray often supports only a specific range of Kubernetes versions, so you may need to upgrade Kubespray itself between Kubernetes upgrades.

**Suppose you're on:**
 * Kubespray 2.29 and K8s 1.30
 * Repo: git clone https://github.com/kubernetes-sigs/kubespray.git
 * Check your Kubespray version: git describe --tags or git branch, git log --oneline -1
 * That will tell us exactly which Kubespray release you're on and whether a direct 2.29 → newer-release path is needed before moving toward Kubernetes 1.33.

**Step 1:**
* Backup etcd + inventory --> Your inventory should remain outside the Kubespray repo or be backed up:inventory/mycluster/. Always back it up before changing Kubespray versions.

**Step 2:**
* Upgrade Kubespray to release supporting K8s 1.31.If you originally deployed from Git (which most Kubespray users do):
  cd kubespray

  git fetch --all --tags

  git checkout release-2.30

  Then update Python dependencies:

  pip install -r requirements.txt

**Step 3:Upgrade Kubernetes**
* Edit: inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml

  kube_version → 1.31

  ansible-playbook \
    -i inventory/mycluster/hosts.yaml \
    upgrade-cluster.yml \
    -b -v

**Step 4: Upgrade Kubernetes**
* Repeat for 1.32
* Edit: inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml
  kube_version → 1.31

  ansible-playbook \
    -i inventory/mycluster/hosts.yaml \
    upgrade-cluster.yml \
    -b -v

**Step 5: Upgrade Kubernetes**
* Repeat for 1.33
* Edit: inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml
  kube_version → 1.31
  ansible-playbook \
    -i inventory/mycluster/hosts.yaml \
    upgrade-cluster.yml \
    -b -v

### Check Current Kubespray Support Matrix

Review the release notes for the Kubespray version you're using and confirm:

* Kubespray 2.29 supports Kubernetes 1.31
* Kubespray version supporting Kubernetes 1.32
* Kubespray version supporting Kubernetes 1.33

Typically, the process looks like:

```text
Kubespray 2.29 + K8s 1.30
      ↓
Upgrade to K8s 1.31
      ↓
Upgrade Kubespray
      ↓
Upgrade to K8s 1.32
      ↓
Upgrade Kubespray
      ↓
Upgrade to K8s 1.33
```

Do not assume the same Kubespray release supports all target versions.

## Pre-Upgrade Validation

Check for deprecated APIs:

```bash
kubectl get apiservices
kubectl api-resources
```

A better option is:

```bash
kubectl krew install deprecations
kubectl deprecations
```

or run:

```bash
kubectl get --raw /metrics | grep deprecated
```

Also install:

```bash
kubectl krew install ns
kubectl krew install resource-capacity
```

to audit workloads before upgrades.

## Verify Control Plane HA

You have 5 masters, which is excellent for rolling upgrades.

Check:

```bash
kubectl get endpoints kubernetes -o yaml
```

You should see all API servers registered.

Check etcd health on all masters:

```bash
ETCDCTL_API=3 etcdctl endpoint health \
  --cluster \
  --cacert=/etc/ssl/etcd/ssl/ca.pem \
  --cert=/etc/ssl/etcd/ssl/admin-master.pem \
  --key=/etc/ssl/etcd/ssl/admin-master-key.pem
```

All members should report healthy.

## etcd Backup Before Every Minor Upgrade

Since you're running stacked etcd:

```bash
ETCDCTL_API=3 etcdctl snapshot save \
/backup/etcd-$(date +%F).db \
--endpoints=https://127.0.0.1:2379 \
--cacert=/etc/ssl/etcd/ssl/ca.pem \
--cert=/etc/ssl/etcd/ssl/admin-master.pem \
--key=/etc/ssl/etcd/ssl/admin-master-key.pem
```

Perform this before each:

* 1.30 → 1.31
* 1.31 → 1.32
* 1.32 → 1.33

## Calico Considerations

Check current Calico version:

```bash
kubectl get pods -n kube-system -l k8s-app=calico-node
```

or:

```bash
kubectl get daemonset calico-node -n kube-system -o yaml | grep image:
```

Some older Calico releases are not validated against newer Kubernetes versions.

Before moving to 1.33, ensure your Calico release supports it.

Check:

```bash
kubectl get tigerastatus
```

(if using Tigera operator)

or inspect the image tag if using manifest deployment.

## Upgrade to 1.31

Edit:

```yaml
kube_version: v1.31.x
```

Run:

```bash
ansible-playbook \
  -i inventory/mycluster/hosts.yaml \
  upgrade-cluster.yml \
  -b -v
```

Monitor:

```bash
watch kubectl get nodes
```

Verify:

```bash
kubectl get pods -A
kubectl get nodes
```

Wait at least a day in production if possible before proceeding.

## Upgrade to 1.32

Update Kubespray if required.

Then:

```yaml
kube_version: v1.32.x
```

Run:

```bash
ansible-playbook \
  -i inventory/mycluster/hosts.yaml \
  upgrade-cluster.yml \
  -b -v
```

Verify cluster health.

## Upgrade to 1.33

Again verify Kubespray support.

Then:

```yaml
kube_version: v1.33.x
```

Run:

```bash
ansible-playbook \
  -i inventory/mycluster/hosts.yaml \
  upgrade-cluster.yml \
  -b -v
```

## Achieving Near-Zero Downtime

The Kubernetes upgrade itself is usually not the downtime source. The critical checks are:

### Ensure every application has multiple replicas

```bash
kubectl get deploy -A
```

Look for:

```text
READY
1/1
```

Those workloads are at risk during node drains.

### PodDisruptionBudgets

Check:

```bash
kubectl get pdb -A
```

For critical apps:

```yaml
minAvailable: 2
```

or

```yaml
maxUnavailable: 1
```

### Verify Drain Behavior

Before the actual upgrade, test:

```bash
kubectl drain worker01 \
  --ignore-daemonsets \
  --delete-emptydir-data
```

If draining a worker causes outages, the upgrade will too.

### Ingress

If using an ingress controller:

```bash
kubectl get deploy -A | grep ingress
```

Ensure at least 2 replicas.

### CoreDNS

Check:

```bash
kubectl get deploy coredns -n kube-system
```

Should normally be:

```text
READY 2/2
```

or more.

## For Your Cluster Size

I would upgrade in this pattern:

```text
1.30 → 1.31
  verify 24h

1.31 → 1.32
  verify 24h

1.32 → 1.33
```

Because you have:

* 5 masters (excellent HA)
* stacked etcd (quorum maintained during rolling upgrades)
* 14 workers (enough capacity for draining)

you should be able to perform rolling upgrades with no application downtime **provided your workloads are replicated and pass drain testing beforehand**. The biggest risk is not the control plane; it's singleton applications, databases, or workloads without proper disruption budgets.

