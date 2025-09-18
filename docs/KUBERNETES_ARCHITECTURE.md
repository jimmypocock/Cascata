# Kubernetes Architecture for Cascata

## Why Kubernetes Makes Sense for Cascata

While Docker Compose works for local development, Kubernetes provides production-grade features that align perfectly with Cascata's architecture:

### Real Benefits for This Project

1. **Auto-scaling for Event Processing**
   - RightHook webhook delivery can scale based on queue depth
   - ChatGTM workers scale with AI processing demands
   - DeSub blockchain indexers scale during high activity periods

2. **Service Mesh for Microservices**
   - Natural separation: ChatGTM, DeSub, RightHook as separate deployments
   - Inter-service communication with Istio/Linkerd
   - Built-in observability and tracing

3. **Job Orchestration**
   - CronJobs for treasury monitoring
   - Jobs for blockchain indexing catchup
   - Batch AI processing tasks

4. **Secret Management**
   - Kubernetes Secrets for API keys
   - External Secrets Operator for cloud providers
   - Sealed Secrets for GitOps

5. **Multi-Environment Management**
   - Same manifests for local (Kind/Minikube) and cloud (EKS/GKE)
   - Environment-specific configs with Kustomize
   - Helm charts for package distribution

## Local Development Setup

### Option 1: Minikube (Recommended for Learning)
```bash
# Install Minikube
brew install minikube

# Start cluster with sufficient resources
minikube start --cpus=4 --memory=8192 --disk-size=30g

# Enable useful addons
minikube addons enable ingress
minikube addons enable metrics-server
minikube addons enable dashboard

# Install kubectl
brew install kubectl

# Verify setup
kubectl get nodes
```

### Option 2: Kind (Kubernetes in Docker)
```bash
# Install Kind
brew install kind

# Create cluster with config
cat <<EOF > kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
  - containerPort: 443
    hostPort: 443
- role: worker
- role: worker
EOF

kind create cluster --config kind-config.yaml --name cascata
```

### Option 3: Docker Desktop Kubernetes
```bash
# Enable in Docker Desktop settings
# Settings -> Kubernetes -> Enable Kubernetes
# This is simplest but less configurable
```

## Project Structure with Kubernetes

```
cascata/
├── k8s/                          # Kubernetes manifests
│   ├── base/                     # Base configurations
│   │   ├── chatgtm/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── hpa.yaml         # Horizontal Pod Autoscaler
│   │   ├── desub/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── cronjob.yaml     # Blockchain monitoring
│   │   ├── righthook/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── hpa.yaml
│   │   ├── postgres/
│   │   │   ├── statefulset.yaml
│   │   │   ├── service.yaml
│   │   │   └── pvc.yaml         # Persistent Volume Claim
│   │   ├── redis/
│   │   │   ├── statefulset.yaml
│   │   │   └── service.yaml
│   │   └── ingress.yaml
│   ├── overlays/                 # Environment-specific configs
│   │   ├── development/
│   │   │   └── kustomization.yaml
│   │   ├── staging/
│   │   │   └── kustomization.yaml
│   │   └── production/
│   │       └── kustomization.yaml
│   └── helm/                     # Helm charts
│       └── cascata/
│           ├── Chart.yaml
│           ├── values.yaml
│           └── templates/
├── skaffold.yaml                 # Hot-reload for K8s development
└── tilt/                         # Alternative to Skaffold
    └── Tiltfile
```

## Key Kubernetes Patterns to Learn

### 1. Deployment Patterns
```yaml
# chatgtm/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chatgtm
  labels:
    app: chatgtm
    component: ai-orchestration
spec:
  replicas: 3
  selector:
    matchLabels:
      app: chatgtm
  template:
    metadata:
      labels:
        app: chatgtm
    spec:
      containers:
      - name: chatgtm
        image: cascata/chatgtm:latest
        ports:
        - containerPort: 3000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: connection-string
        - name: REDIS_URL
          value: redis://redis:6379
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 10
```

### 2. StatefulSet for Databases
```yaml
# postgres/statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:17-alpine
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_DB
          value: cascata
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: username
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

### 3. CronJob for Blockchain Monitoring
```yaml
# desub/cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: treasury-monitor
spec:
  schedule: "*/5 * * * *"  # Every 5 minutes
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: monitor
            image: cascata/desub:latest
            command: ["node", "scripts/monitor-treasuries.js"]
            env:
            - name: RPC_URL
              valueFrom:
                secretKeyRef:
                  name: blockchain-secret
                  key: rpc-url
          restartPolicy: OnFailure
```

### 4. Horizontal Pod Autoscaler
```yaml
# righthook/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: righthook
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: righthook
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

## Development Workflow with Skaffold

```yaml
# skaffold.yaml
apiVersion: skaffold/v3
kind: Config
metadata:
  name: cascata
build:
  artifacts:
  - image: cascata/chatgtm
    context: services/chatgtm
    docker:
      dockerfile: Dockerfile
  - image: cascata/desub
    context: services/desub
    docker:
      dockerfile: Dockerfile
  - image: cascata/righthook
    context: services/righthook
    docker:
      dockerfile: Dockerfile.rust
  local:
    push: false
deploy:
  kubectl:
    manifests:
    - k8s/base/**/*.yaml
portForward:
- resourceType: service
  resourceName: chatgtm
  namespace: default
  port: 3000
  localPort: 3000
- resourceType: service
  resourceName: postgres
  namespace: default
  port: 5432
  localPort: 5432
```

## GitOps with ArgoCD (Advanced)

```yaml
# argocd/application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cascata
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/yourusername/cascata
    targetRevision: HEAD
    path: k8s/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: cascata
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## Observability Stack

### Prometheus + Grafana
```bash
# Install with Helm
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace

# Access Grafana
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
```

### OpenTelemetry
```yaml
# otel-collector.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: otel-collector-config
data:
  config.yaml: |
    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
    exporters:
      prometheus:
        endpoint: "0.0.0.0:8889"
      jaeger:
        endpoint: jaeger:14250
    service:
      pipelines:
        traces:
          receivers: [otlp]
          exporters: [jaeger]
        metrics:
          receivers: [otlp]
          exporters: [prometheus]
```

## Learning Path

### Phase 1: Local Development (Week 1)
1. Set up Minikube/Kind
2. Deploy basic services with kubectl
3. Understand Pods, Services, Deployments
4. Work with ConfigMaps and Secrets
5. Set up port forwarding

### Phase 2: Application Deployment (Week 2)
1. Create Dockerfiles for all services
2. Write Kubernetes manifests
3. Implement health checks
4. Configure resource limits
5. Set up persistent storage

### Phase 3: Advanced Patterns (Week 3)
1. Implement HPA for auto-scaling
2. Set up Ingress for routing
3. Use Helm for packaging
4. Implement rolling updates
5. Configure network policies

### Phase 4: Production Practices (Week 4)
1. GitOps with ArgoCD
2. Monitoring with Prometheus
3. Logging with ELK/Loki
4. Service mesh with Istio
5. Backup and disaster recovery

## Real-World Skills You'll Learn

1. **Container Orchestration**
   - Managing multi-container applications
   - Service discovery and load balancing
   - Rolling updates and rollbacks

2. **Cloud-Native Development**
   - 12-factor app principles
   - Microservices architecture
   - Event-driven systems

3. **DevOps Practices**
   - Infrastructure as Code
   - GitOps workflows
   - CI/CD pipelines

4. **Production Operations**
   - Monitoring and alerting
   - Log aggregation
   - Performance tuning
   - Incident response

## Interview-Ready Topics

After implementing Kubernetes for Cascata, you'll be able to discuss:

- **Deployment strategies** (Blue-green, Canary, Rolling)
- **Scaling patterns** (HPA, VPA, Cluster Autoscaler)
- **Service mesh** benefits and implementation
- **Observability** with Prometheus, Grafana, Jaeger
- **GitOps** and declarative infrastructure
- **Security** (RBAC, Network Policies, Pod Security Policies)
- **Troubleshooting** common Kubernetes issues
- **Cost optimization** strategies

## Next Steps

1. Start with Minikube for learning basics
2. Deploy Cascata services one by one
3. Add complexity gradually (HPA, Ingress, etc.)
4. Document your learnings and challenges
5. Create a blog post or video about your setup

This gives you real Kubernetes experience with a meaningful project, making you much more competitive for roles requiring K8s knowledge!