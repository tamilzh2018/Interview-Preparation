A simple way is to use a small Python Flask app that exposes Prometheus metrics.

### app.py

```python
from flask import Flask
from prometheus_client import Counter, generate_latest
from prometheus_client import CONTENT_TYPE_LATEST

app = Flask(__name__)

REQUEST_COUNT = Counter(
    "http_requests_total",
    "Total HTTP Requests"
)

@app.route("/")
def home():
    REQUEST_COUNT.inc()
    return "Hello Kubernetes!"

@app.route("/metrics")
def metrics():
    return generate_latest(), 200, {
        "Content-Type": CONTENT_TYPE_LATEST
    }

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
```

### requirements.txt

```text
flask
prometheus-client
```

### Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY app.py .

EXPOSE 8080

CMD ["python", "app.py"]
```

### Build and push

Replace `<your-dockerhub-user>`:

```bash
docker build -t <your-dockerhub-user>/prom-demo:v1 .
docker push <your-dockerhub-user>/prom-demo:v1
```

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prom-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prom-demo
  template:
    metadata:
      labels:
        app: prom-demo
    spec:
      containers:
      - name: prom-demo
        image: <your-dockerhub-user>/prom-demo:v1
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
          limits:
            cpu: 500m
            memory: 128Mi
```

### Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: prom-demo
spec:
  selector:
    app: prom-demo
  ports:
  - port: 80
    targetPort: 8080
```

### Test metrics

Port-forward:

```bash
kubectl port-forward svc/prom-demo 8080:80
```

Open:

```text
http://localhost:8080/
```

Then check:

```text
http://localhost:8080/metrics
```

You should see:

```text
# HELP http_requests_total Total HTTP Requests
# TYPE http_requests_total counter
http_requests_total 15.0
```

Every request to `/` increments the counter.

### Generate traffic

```bash
while true; do
  curl http://localhost:8080 > /dev/null
done
```

Then refresh `/metrics` and you'll see `http_requests_total` increasing.

### Next step: HPA on request rate

To scale on requests/sec, you'll need:

1. Prometheus scraping `/metrics`
2. Prometheus Adapter exposing metrics to Kubernetes
3. An HPA using a custom metric derived from `http_requests_total`
# You MUST define this in Prometheus Adapter:
kubectl port-forward svc/prometheus-kube-prometheus-prometheus 9090:9090

helm upgrade --install adapter prometheus-community/prometheus-adapter -f values.yaml

rules:
  default: false
  custom:
    - seriesQuery: 'http_requests_total'
      resources:
        overrides:
          namespace:
            resource: namespace
          pod:
            resource: pod
      name:
        matches: "http_requests_total"
        as: "http_requests_per_second"
      metricsQuery: 'rate(http_requests_total[1m])'


kubectl get --raw "/apis/custom.metrics.k8s.io/v1beta1"