# 1. What is Docker?
**Docker is a containerization technology that packages applications with dependencies using OS-level virtualization, enabling consistent and portable deployment across environments.**

Docker is a **containerization platform** that packages an application and its dependencies into a lightweight, portable unit called a **container**.

A container runs consistently across environments like:

* Dev
* QA
* Production
* Cloud / On-prem
# container lifecycle flow
Created (→ not executing yet)
   ↓
Running (→ main process is alive)
   ↓
Paused (optional) → processes suspended (SIGSTOP)
   ↓
Stopped / Exited → main process ended (exit code stored)
   ↓
Removed (→ no longer exists)
# 2. Difference between Image and Container

| Image                  | Container               |
| ---------------------- | ----------------------- |
| Read-only template     | Running instance        |
| Built using Dockerfile | Created from image      |
| Immutable              | Mutable (runtime state) |

Example:

```text 
Image: nginx:latest
Container: running nginx process
```

# 3. What happens when you run `docker run`?

```bash 
docker run nginx
```

Internally:
Pull Image (if needed)
   ↓
Create Container
   ↓
Start Container
   ↓
Attach STDOUT/STDIN (optional)
   ↓
Run main process (PID 1)

1. Pull image (if not present)
2. Create writable container layer
3. Allocate network interface
4. Start container process
5. Execute entrypoint (nginx)

# 4. Dockerfile Example

```dockerfile "
FROM node:18

WORKDIR /app

COPY package.json .
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

# 5. Difference between CMD and ENTRYPOINT

| CMD               | ENTRYPOINT       |
| ----------------- | ---------------- |
| Default arguments | Fixed executable |
| Can be overridden | Hard to override |

Example:

```dockerfile 
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]
```

# 6. Docker Networking Types

### 1. Bridge (default)

* Containers communicate on same host

### 2. Host

* Uses host network directly

### 3. None

* No networking

### 4. Overlay

* Multi-host networking (used in Swarm/Kubernetes)

# 7. How containers communicate?

Example:

```text 
frontend container → backend container
```

Using:

* Docker network bridge
* Service name DNS
* Kubernetes service (in K8s environments)

# 8. What is Docker Volumes?

Used for **persistent storage**

Without volume:

```text 
Container deleted → data lost
```

With volume:

```text 
Data persists outside container lifecycle
```

Example:

```bash id="m1c8pw"
docker run -v mydata:/app/data nginx
```

---

# 9. Bind Mount vs Volume

| Volume            | Bind Mount       |
| ----------------- | ---------------- |
| Managed by Docker | Direct host path |
| Portable          | Host-dependent   |
| Recommended       | Debugging only   |

---

# 10. How Docker handles isolation?

Docker uses Linux kernel features:

* Namespaces (process, network isolation)
* cgroups (resource limits)
* Union FS (layered filesystem)

---

# 11. What is Docker Layering?

Each Dockerfile instruction creates a layer:

```dockerfile id="l2x9qv"
FROM ubuntu
RUN apt-get update
COPY app /
```

Benefits:

* Caching
* Faster builds
* Reusability

---

# 12. How to reduce Docker image size?

Senior-level answer:

* Use **multi-stage builds**
* Use minimal base images (`alpine`)
* Remove unnecessary dependencies
* Combine RUN commands
* Avoid caching junk files

Example:

```dockerfile id="z7k1pq"
FROM node:18 AS build
WORKDIR /app
COPY . .
RUN npm install && npm run build

FROM node:18-alpine
COPY --from=build /app/dist /app
CMD ["node", "app"]
```

---

# 13. Difference between Docker and Virtual Machine

| Docker            | VM               |
| ----------------- | ---------------- |
| Shares OS kernel  | Full OS per VM   |
| Lightweight       | Heavy            |
| Starts in seconds | Minutes          |
| Less isolation    | Strong isolation |

---

# 14. How do you debug a running container?

Commands:

```bash id="d9k3pl"
docker ps
docker logs <container>
docker exec -it <container> sh
docker inspect <container>
docker container stats  -->View resource usage stats
```

---

# 15. What happens if container crashes?

Depends on restart policy:

```bash 
docker run -d --name my-web-app --restart unless-stopped nginx
```

| Policy         | Behavior                        |
| -------------- | ------------------------------- |
| no(default)    | Do not restart                  |
| always         | Always restart                  |
| on-failure     | Restart only on error           |
| unless-stopped | Restart unless manually stopped |

# 16. Docker Security Best Practices

Senior-level answer:

* Run as non-root user
* Use minimal base images
* Scan images (Trivy, Snyk)
* Do not store secrets in image
* Use read-only filesystem
* Limit CPU/memory
* Use signed images (Docker Content Trust)


# 17. How does Docker integrate with Kubernetes?

* Docker builds images
* Images pushed to registry
* Kubernetes pulls image and runs as pod

Flow:

```text id="k8flow"
Docker build → Docker push → Kubernetes pull → Pod run
```

# 18. What is Docker Registry?

A storage system for images:

* Docker Hub
* AWS ECR
* GCP Artifact Registry
* Azure ACR

# 19. What is difference between Docker Compose and Kubernetes?

| Docker Compose | Kubernetes           |
| -------------- | -------------------- |
| Single host    | Multi-node cluster   |
| Simple         | Complex but scalable |
| Dev/testing    | Production           |


# 20. Senior Scenario Question

### Q: A container works locally but fails in production. How do you debug?

Answer:

1. Compare image versions
2. Check environment variables
3. Inspect logs (`docker logs`)
4. Validate network connectivity
5. Check volume mounts
6. Verify base image differences
7. Check CPU/memory limits
8. Reproduce using same image locally
9. Use `docker exec` for inspection
10. Check entrypoint/command differences

# Difference between stop and kill?
stop → graceful (SIGTERM)
kill → immediate (SIGKILL)
# What is difference between restart and recreate?
Restart → same container instance
Recreate → new container instance
# Can a stopped container retain data?
Yes, if:
Data is stored in volumes
Or bind mounts

**Docker networking can feel confusing at first because containers look like small isolated computers. The key idea is:**

> **Every container runs in its own network namespace** (its own virtual network environment), and Docker provides ways for containers to communicate with each other and with the outside world.

Using Docker Version: 29.x
# 1. Why Docker Networking Exists

Imagine you have:

* A web application container
* A database container

The web app needs to talk to the database.

Docker networking provides:

* Container-to-container communication
* Container-to-host communication
* Container-to-internet communication
* Isolation and security

# 2. Basic Network Concepts You Should Know

Before Docker, understand these terms:

### IP Address

Like a house address.
**Example:**
192.168.1.10
### Port
Like a room number inside a house.
**Examples:**
80   -> HTTP
443  -> HTTPS
3306 -> MySQL
5432 -> PostgreSQL
### Network Interface
A device used for networking.
**Examples:**
eth0
wlan0
### Router
Forwards traffic between networks.
### NAT (Network Address Translation)
Allows private IPs to access the internet.
Docker uses NAT heavily.
# 3. What Happens When Docker Starts?
When Docker Engine starts, it creates a virtual bridge network called:
docker network ls
**Output:**
NETWORK ID     NAME      DRIVER
xxxxxx         bridge    bridge
xxxxxx         host      host
xxxxxx         none      null
**Default networks:**
* bridge
* host
* none
# 4. Bridge Network (Most Important)
This is Docker's default networking mode.
**Create a container:**
docker run -d nginx
**Docker automatically:**
1. Creates a virtual Ethernet pair (veth)
2. Connects one end to container
3. Connects other end to docker bridge
**Diagram:**
Container A
  eth0
    |
    |
  veth
    |
docker0 bridge
    |
Host Machine
# 5. The docker0 Bridge
**On Linux:**
ip addr
**You may see:**
docker0
172.17.0.1/16
**Docker assigns IPs like:**
172.17.0.2
172.17.0.3
172.17.0.4
**Example:**
docker run -dit ubuntu
docker inspect <container-id>
**Output:**
"IPAddress": "172.17.0.2"
# 6. Container to Internet Communication
**Suppose container IP:**
172.17.0.2
**Container wants:**
google.com
**Flow:**
Container
   |
docker0
   |
Host
   |
NAT
   |
Internet
**Docker uses:**
iptables NAT rules to translate container addresses.
# 7. Port Mapping
Very important.
**Suppose nginx runs inside container:**
Container Port = 80
**Host cannot directly access it.**
docker run -d -p 8080:80 nginx
**Meaning:**
Host Port      -> Container Port
8080           -> 80
**Now:**
http://localhost:8080

reaches nginx.
**Diagram:**
Browser
   |
localhost:8080
   |
Host Port 8080
   |
Docker NAT
   |
Container Port 80
# 8. Viewing Port Mappings
docker ps
**Example:**
0.0.0.0:8080->80/tcp
**Meaning:**
host:8080
container:80
# 9. User-Defined Bridge Networks
Best practice.
**Create:**
docker network create mynetwork
**Check:**
docker network ls
**Run containers:**
docker run -dit --name web --network mynetwork nginx
docker run -dit --name db --network mynetwork mysql
# 10. DNS Between Containers
On custom networks Docker provides automatic DNS.
**Container web can reach db using:**
db
**instead of:**
172.18.0.5
**Example:**
ping db
works.
**Diagram:**
web
 |
 | db
 |
 V
database container
This is one of the biggest advantages of user-defined networks.
# 11. Why Default Bridge Is Less Useful
**Default bridge:**
Container A and Container B cannot reliably resolve each other by name.
**User-defined bridge:**
web --> db works automatically.
# 12. Inspecting Networks
**View details:**
docker network inspect mynetwork
**Output includes:**
* subnet
* gateway
* connected containers
* IP addresses
**Example:**
json
{
  "Subnet": "172.18.0.0/16",
  "Gateway": "172.18.0.1"
}
# 13. Host Network Mode
Normally:

Container
     |
Virtual Network
     |
Host
Host mode removes isolation.
**Run:**
docker run --network host nginx
Now nginx directly uses host network.
**Diagram:**
Container
      |
Host Network Stack
**Benefits:**
* Faster
* No NAT
Drawbacks:
* Less isolation
* Port conflicts
**Example:**
If nginx listens on:80
host port 80 is used directly.
# 14. None Network Mode
**Complete isolation.**
docker run --network none ubuntu
**Container gets:**
* lo(loopback only)
* No internet.
* No external access.
**Diagram:**
Container
   |
 No Network
# 15. Container-to-Container Communication

**Example:**
docker network create appnet
**Run database:**
docker run -d \
  --name db \
  --network appnet \
  mysql
**Run backend:**
docker run -d \
  --name backend \
  --network appnet \
  my-api
**Backend connection string:**
mysql://db:3306
**Notice:**
db is container name.No IP needed.
# 16. Overlay Networks (Docker Swarm)
Used across multiple hosts.
**Example:**
Server A
  Container 1

Server B
  Container 2

Overlay network makes them appear on same virtual network.
**Diagram:**
Host A
   |
 Overlay
   |
Host B

**Used in:**
* Docker Swarm
* Multi-host deployments
# 17. Macvlan Network
Container gets its own IP on physical LAN.
**Example:**
Host      : 192.168.1.10
Container : 192.168.1.50

Container appears as a separate machine.
**Useful for:**
 Legacy applications
* Network appliances
# 18. Important Commands
### List networks
docker network ls
### Inspect network
docker network inspect bridge
### Create network
docker network create mynet
### Remove network
docker network rm mynet
### Connect container
docker network connect mynet container1
### Disconnect container
docker network disconnect mynet container1
# 19. Real-World Example
**A typical web application:**
Frontend (React)
Backend  (Node.js)
Database (PostgreSQL)
**Network:**
frontend
    |
    v
backend
    |
    v
database
**Docker Compose:**
services:
  frontend:
    build: ./frontend

  backend:
    build: ./backend

  db:
    image: postgres

Docker Compose automatically creates a network.

**Backend can reach:**
db:5432
**Frontend can reach:**
backend:3000
using service names.
# 20. The Mental Model to Remember
Think of Docker networking as a virtual office building:

   * Host Machine = Building
   * Containers = Rooms
   * IP Address = Room Address
   * Port = Door Number
   * Bridge Network = Hallway(passageway that connects multiple rooms)
   * Docker DNS = Reception Desk
   * Port Mapping = Building Entrance
**A container:**
1. Gets its own network namespace.
2. Usually connects to a bridge network.
3. Gets a private IP.
4. Uses NAT to reach the internet.
5. Uses port mapping (`-p`) to expose services outside.
6. Can communicate with other containers on the same Docker network using container/service names.

# Docker networking troubleshooting (`docker inspect`, `ip addr`, `ss`, `netstat`, `tcpdump`)

Docker networking troubleshooting is mostly about answering **three questions**:

1. Can the container reach the network?
2. Can containers reach each other?
3. Can the host or external users reach the container?

A systematic approach makes debugging much easier.

# 1. First Check: Is the Container Running?

docker ps
Example:

CONTAINER ID   IMAGE    STATUS
abc123         nginx    Up 5 minutes

If the container isn't running:
docker ps -a
Check logs:

docker logs <container_id>

# 2. Check Which Network the Container Uses

docker inspect <container_name>

Look for:

json
"Networks": {
  "bridge": {
    "IPAddress": "172.17.0.2"
  }
}

Or:

docker inspect -f '{{json .NetworkSettings.Networks}}' <container>

# 3. Verify the Container Has an IP Address

Inside the container:

docker exec -it <container> sh
or
bash
docker exec -it <container> bash

Then:

ip addr
You should see something like:

eth0
172.18.0.5/16

If no IP exists, the container may not be attached to a network.

# 4. Test Internet Connectivity

Inside the container:

ping 8.8.8.8

If that works:

ping google.com

Results:

### Case A
ping 8.8.8.8 works
ping google.com fails

Problem:

DNS issue

### Case B
Both fail
Problem:

Network routing/NAT issue
# 5. Check DNS Resolution
Inside container:

cat /etc/resolv.conf
Example:
nameserver 127.0.0.11

Docker uses an embedded DNS server.

Test:

nslookup google.com
or

getent hosts google.com
If DNS fails, try:

docker run --dns 8.8.8.8 ubuntu
# 6. Troubleshoot Container-to-Container Communication

Suppose: web and db are on the same network.
Check:

docker network inspect mynetwork

Verify both appear under:
json
"Containers"

Example:
web
db

If one is missing:

docker network connect mynetwork db

# 7. Test DNS Between Containers

From web container:

ping db
or
nslookup db

If it fails:

### Check network
docker network inspect mynetwork

### Verify both containers are attached

Most communication failures come from containers being on different networks.

# 8. Verify Port Listening Inside Container

A common mistake:
Port mapped correctly
Application not listening

Inside container:

ss -tulpn
or

netstat -tulpn
Example:

LISTEN 0 511 0.0.0.0:80

Good.

Bad:

LISTEN 127.0.0.1:80

The application listens only on localhost.

External traffic cannot reach it.
Use:

0.0.0.0

instead.


# 9. Check Port Mapping

View mappings:
docker ps

Example:

0.0.0.0:8080->80/tcp

Or:

docker port <container>

Example:

80/tcp -> 0.0.0.0:8080

# 10. Test Connectivity From Host

Suppose:
docker run -d -p 8080:80 nginx
Check:

curl localhost:8080

Expected:
html
<html>...

If it fails:

### Verify nginx

docker logs container

### Verify listening

docker exec container ss -tulpn

# 11. Check Docker Networks

List:
docker network ls
Example:

bridge
host
none
mynetwork

Inspect:

docker network inspect bridge

Useful information:

* subnet
* gateway
* connected containers
# 12. Check Host Firewall

Sometimes Docker is correct but firewall blocks traffic.
Linux:
sudo ufw status

or

sudo firewall-cmd --list-all
Check whether port is allowed:

8080/tcp

# 13. Check Docker NAT Rules

Docker relies heavily on iptables.

View:

sudo iptables -t nat -L -n
Look for:

DOCKER

chain entries.
Example:

tcp dpt:8080 -> 172.17.0.2:80

If Docker rules are missing, Docker networking may be broken.

# 14. Check the Docker Bridge

On Linux:

ip addr show docker0
Example:

docker0
172.17.0.1/16

If missing:
Docker bridge issue
Restart Docker:
sudo systemctl restart docker

# 15. Use Curl Instead of Ping

Many containers don't include ping.

Use:

curl http://service:8080

Example:

curl http://db:5432

or

curl http://backend:3000

More realistic than ping because it tests the actual application.

# 16. Debug Network Traffic

Install tools:
apt update
apt install tcpdump

Capture packets:
tcpdump -i any port 80

Useful when:

* Requests disappear
* Connection resets occur
* Load balancers fail

# 17. Common Real-World Problems

## Problem 1: "Connection Refused"

curl localhost:8080
Connection refused

Usually:

* App crashed
* Wrong port
* App not listening

Check:

bash
docker logs
ss -tulpn
## Problem 2: "Container Cannot Reach Internet"

Test:

ping 8.8.8.8

Possible causes:

* Broken NAT
* Firewall
* Docker daemon issue

Restart Docker:

sudo systemctl restart docker

## Problem 3: "web Cannot Reach db"

Check:

docker network inspect mynetwork

Usually:

Different networks

or

Wrong hostname

Correct:

postgres://db:5432

Not:

postgres://localhost:5432

Inside a container, `localhost` means **that same container**, not another one.
## Problem 4: "Works in Browser but Not Container"

Example:

Host: localhost:5000
Container tries localhost:5000

Inside container:

localhost != host machine

Use:
* Host IP address
* Special hostname such as `host.docker.internal` (supported on Docker Desktop and many modern Docker setups)

# 18. Essential Troubleshooting Commands Cheat Sheet

docker ps
docker logs <container>
docker inspect <container>
docker network ls
docker network inspect <network>
docker exec -it <container> sh
ip addr
ip route
ping 8.8.8.8
ping google.com
nslookup google.com
curl http://service:port
ss -tulpn
docker port <container>
iptables -t nat -L -n
ip addr show docker0

# Debugging Workflow

When networking fails, follow this order to identifies the problem in a few minutes instead of randomly trying fixes:

Container Running?
        ↓
Has IP Address?
        ↓
Can Reach Internet?
        ↓
DNS Working?
        ↓
Correct Network?
        ↓
Port Listening?
        ↓
Port Published?
        ↓
Firewall/NAT?



