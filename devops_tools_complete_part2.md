# DevOps Tools Complete Guide: Part 2
## Kubernetes, Jenkins, CI/CD, IaC, Monitoring & Advanced Tools

---

# 🐳 SECTION 2: KUBERNETES (Questions 16-35)

## Q16: What is Kubernetes and what problems does it solve?

**Answer:**
Kubernetes (K8s) is a container orchestration platform automating deployment, scaling, and management of containerized applications at scale.

**Problems Kubernetes Solves:**

1. **Container Orchestration**: Scheduling containers across multiple nodes
2. **Scaling**: Automatically add/remove containers based on demand
3. **High Availability**: Restart failed containers, replace unhealthy pods
4. **Rolling Updates**: Zero-downtime deployments
5. **Service Discovery**: DNS-based service location
6. **Load Balancing**: Distribute traffic across containers
7. **Storage Orchestration**: Manage persistent data
8. **Resource Management**: CPU/Memory limits and allocation

**Kubernetes Architecture:**

```
┌─────────────────────────────────────────────────┐
│            Kubernetes Cluster                   │
├──────────────────────┬──────────────────────────┤
│   Control Plane      │    Worker Nodes          │
├──────────────────────┼──────────────────────────┤
│ • API Server         │  ┌──────────────────┐   │
│ • etcd (database)    │  │   Node 1         │   │
│ • Scheduler          │  │ ┌──────────────┐ │   │
│ • Controller Manager │  │ │ Pod A        │ │   │
│ • Cloud Controller   │  │ │ Pod B        │ │   │
│                      │  │ └──────────────┘ │   │
│                      │  │  kubelet, kube-proxy
│                      │  └──────────────────┘   │
│                      │                         │
│                      │  ┌──────────────────┐   │
│                      │  │   Node 2         │   │
│                      │  │ ┌──────────────┐ │   │
│                      │  │ │ Pod C        │ │   │
│                      │  │ │ Pod D        │ │   │
│                      │  │ └──────────────┘ │   │
│                      │  └──────────────────┘   │
└──────────────────────┴──────────────────────────┘
```

**Core Components:**

**Control Plane:**
- **API Server**: REST interface for cluster management
- **etcd**: Distributed key-value database (cluster state)
- **Scheduler**: Assigns pods to nodes
- **Controller Manager**: Runs controller processes
- **Cloud Controller Manager**: Cloud-specific logic

**Worker Nodes:**
- **kubelet**: Agent ensuring containers run
- **kube-proxy**: Network proxy for services
- **Container Runtime**: Docker, containerd, CRI-O

**Key Concepts:**

| Concept | Description |
|---------|-------------|
| Pod | Smallest deployable unit, one or more containers |
| Deployment | Declarative updates for pods/replicas |
| Service | Network abstraction for pod access |
| ConfigMap | Non-secret configuration data |
| Secret | Sensitive data (passwords, tokens) |
| Namespace | Virtual cluster isolation |
| RBAC | Role-based access control |
| Ingress | HTTP/HTTPS routing |
| PersistentVolume | Storage abstraction |

**Kubernetes vs Docker Compose:**

| Aspect | Kubernetes | Docker Compose |
|--------|-----------|-----------------|
| Complexity | High | Low |
| Scalability | Multi-node | Single host |
| HA/Failover | Built-in | Manual |
| Production | Yes | No |
| Learning curve | Steep | Shallow |
| Use case | Large-scale | Development |

---

## Q17: What is a Pod and what are Deployments?

**Answer:**
**Pod**: Smallest deployable unit in Kubernetes, wrapper around one or more containers (usually one).

**Pod YAML:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  labels:
    app: web
    version: v1
  namespace: default
spec:
  restartPolicy: Always
  
  containers:
  - name: app
    image: my-app:1.0
    imagePullPolicy: IfNotPresent
    ports:
    - containerPort: 5000
      name: http
    
    resources:
      requests:
        memory: "256Mi"
        cpu: "250m"
      limits:
        memory: "512Mi"
        cpu: "500m"
    
    livenessProbe:
      httpGet:
        path: /health
        port: 5000
      initialDelaySeconds: 30
      periodSeconds: 10
    
    readinessProbe:
      httpGet:
        path: /ready
        port: 5000
      initialDelaySeconds: 10
      periodSeconds: 5
    
    env:
    - name: DATABASE_URL
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: connection-string
    
    volumeMounts:
    - name: config
      mountPath: /etc/config
    - name: logs
      mountPath: /var/log/app
  
  volumes:
  - name: config
    configMap:
      name: app-config
  - name: logs
    emptyDir: {}
  
  nodeSelector:
    disktype: ssd
```

**Why Pods (Why not just containers)?**
1. **Sidecar pattern**: Log forwarder, monitoring agent
2. **Shared networking**: Multiple containers share IP
3. **Shared storage**: Volumes accessible to all containers

**Deployment: Declarative Pod Management**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: production
  labels:
    app: web
spec:
  replicas: 3  # Number of pods
  
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Extra pods during update
      maxUnavailable: 0  # Pods that can be down
  
  selector:
    matchLabels:
      app: web
  
  template:
    metadata:
      labels:
        app: web
        version: v1
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - web
              topologyKey: kubernetes.io/hostname
      
      containers:
      - name: app
        image: my-app:1.0
        imagePullPolicy: Always
        ports:
        - containerPort: 5000
        
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        
        livenessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3
        
        readinessProbe:
          httpGet:
            path: /ready
            port: 5000
          initialDelaySeconds: 10
          periodSeconds: 5
          failureThreshold: 2
        
        lifecycle:
          preStop:
            exec:
              command: ["/bin/sh", "-c", "sleep 15"]
```

**Deployment Operations:**

```bash
# Create deployment
kubectl create deployment web-app --image=my-app:1.0

# Or from YAML
kubectl apply -f deployment.yaml

# Check status
kubectl get deployments
kubectl describe deployment web-app

# Scale deployment
kubectl scale deployment web-app --replicas=5

# Update image
kubectl set image deployment/web-app app=my-app:2.0

# Rollout history
kubectl rollout history deployment/web-app

# Rollback to previous version
kubectl rollout undo deployment/web-app

# View pods
kubectl get pods
kubectl logs pod-name
kubectl exec -it pod-name -- /bin/bash

# Delete deployment
kubectl delete deployment web-app
```

**Rolling Update Strategy:**

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1          # Allow 1 extra pod during update
    maxUnavailable: 0    # Keep all pods running
```

**Timeline:**
```
Time: 0s
Replicas: 3 (v1.0)

Time: 5s
Replicas: 3 (v1.0) + 1 (v2.0) = 4 total

Time: 10s
Replicas: 2 (v1.0) + 2 (v2.0) = 4 total

Time: 15s
Replicas: 1 (v1.0) + 3 (v2.0) = 4 total

Time: 20s
Replicas: 0 (v1.0) + 3 (v2.0) = 3 total
```

**StatefulSet (for stateful apps):**

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql-cluster
spec:
  serviceName: mysql
  replicas: 3
  
  selector:
    matchLabels:
      app: mysql
  
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        ports:
        - containerPort: 3306
        
        volumeMounts:
        - name: mysql-data
          mountPath: /var/lib/mysql
  
  volumeClaimTemplates:
  - metadata:
      name: mysql-data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: fast-ssd
      resources:
        requests:
          storage: 100Gi
```

**StatefulSet Properties:**
- Ordered pod names: mysql-cluster-0, mysql-cluster-1, mysql-cluster-2
- Ordered deployment/scaling
- Persistent storage per pod
- Network identity persistence

**Best Practices:**
- ✅ Always set resource requests/limits
- ✅ Use liveness and readiness probes
- ✅ Use rolling updates for deployments
- ✅ Set pod disruption budgets
- ✅ Use node affinity for pod placement
- ✅ Use ImagePullPolicy: IfNotPresent for stability
- ❌ Don't use latest tag
- ❌ Don't run without health checks
- ❌ Don't assume pod stickiness

---

## Q18: What are Kubernetes Services and Ingress?

**Answer:**
Services provide stable network endpoint for accessing pods (which are ephemeral). Ingress provides HTTP/HTTPS routing.

**Service Types:**

**1. ClusterIP (Default)**
- Internal-only service
- Accessible within cluster
- Best for: Microservices communication

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  clusterIP: 10.0.0.42  # Optional: specific IP
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 5000
    protocol: TCP
    name: http
```

**Usage from another pod:**
```bash
# Via cluster DNS
curl http://web-service.default.svc.cluster.local
# Or shorter
curl http://web-service
```

**2. NodePort**
- Exposes service on node IP
- Accessible from outside cluster
- Uses port range: 30000-32767
- Best for: Small apps, testing

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 5000
    nodePort: 30080  # Optional
```

**Access:** `http://node-ip:30080`

**3. LoadBalancer**
- Cloud load balancer (AWS ELB, GCP LB)
- Exposes service externally
- Each service gets external IP
- Best for: Production external access

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 5000
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 3600
```

**4. ExternalName**
- Maps to external DNS
- No load balancing
- Best for: External API access

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: db.example.com
  ports:
  - port: 5432
```

**Ingress: HTTP/HTTPS Routing**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  
  tls:
  - hosts:
    - app.example.com
    secretName: app-tls
  
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
      
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
  
  - host: admin.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: admin-service
            port:
              number: 3000
```

**Ingress Controller Installation (Nginx):**

```bash
# Add Helm repo
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Install Ingress Controller
helm install nginx ingress-nginx/ingress-nginx \
  -n ingress-nginx \
  --create-namespace \
  --values values.yaml

# Verify
kubectl get ingress
kubectl describe ingress web-ingress
```

**Service Discovery:**

```bash
# List services
kubectl get svc

# Describe service
kubectl describe svc web-service

# Get endpoints (actual pods)
kubectl get endpoints web-service

# DNS resolution from pod
kubectl exec -it pod-name -- nslookup web-service
```

**Network Policy (Firewall Rules):**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  ingress: []  # No ingress allowed

---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 5000
```

**Best Practices:**
- ✅ Use LoadBalancer for production
- ✅ Use Ingress for multiple services
- ✅ Implement NetworkPolicies
- ✅ Use Service discovery via DNS
- ✅ Set appropriate sessionAffinity
- ✅ Monitor service endpoints
- ❌ Don't expose unnecessary services
- ❌ Don't rely on Pod IPs (ephemeral)

---

## Q19: What are ConfigMaps and Secrets?

**Answer:**
ConfigMaps store non-sensitive configuration. Secrets store sensitive data with optional encryption.

**ConfigMap: Configuration Management**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  DATABASE_HOST: "db.example.com"
  DATABASE_PORT: "5432"
  LOG_LEVEL: "info"
  
  # Multi-line config files
  nginx.conf: |
    server {
      listen 80;
      server_name _;
      location / {
        proxy_pass http://localhost:5000;
      }
    }
  
  app-settings.json: |
    {
      "features": {
        "newUI": true,
        "betaAPI": false
      }
    }
```

**ConfigMap Usage in Pod:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app
spec:
  containers:
  - name: app
    image: my-app:1.0
    
    # Method 1: Environment variables
    env:
    - name: DATABASE_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DATABASE_HOST
    
    - name: LOG_LEVEL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: LOG_LEVEL
    
    # Method 2: Mount as file
    volumeMounts:
    - name: config
      mountPath: /etc/config
    
    - name: nginx-config
      mountPath: /etc/nginx/conf.d/default.conf
      subPath: nginx.conf
  
  volumes:
  - name: config
    configMap:
      name: app-config
  
  - name: nginx-config
    configMap:
      name: app-config
      items:
      - key: nginx.conf
        path: default.conf
```

**ConfigMap CLI:**

```bash
# Create from literal
kubectl create configmap app-config \
  --from-literal=DATABASE_HOST=db.example.com \
  --from-literal=LOG_LEVEL=info

# Create from file
kubectl create configmap nginx-config \
  --from-file=nginx.conf

# Create from directory
kubectl create configmap app-files \
  --from-file=./config/

# Get ConfigMap
kubectl get configmap
kubectl describe configmap app-config

# Edit ConfigMap
kubectl edit configmap app-config

# Delete
kubectl delete configmap app-config
```

**Secrets: Sensitive Data**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:  # Automatically base64 encoded
  username: postgres
  password: SecurePassword123!
  connection-string: postgresql://postgres:SecurePassword123!@db:5432/myapp

---
# Or pre-encoded data:
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: cG9zdGdyZXM=  # base64 encoded
  password: U2VjdXJlUGFzc3dvcmQxMjMh
```

**Secret Types:**

| Type | Purpose |
|------|---------|
| Opaque | Generic secret (default) |
| docker-registry | Docker registry credentials |
| basic-auth | Basic authentication |
| ssh-auth | SSH key |
| tls | TLS certificate + key |
| bootstrap.kubernetes.io/token | Bootstrap token |

**Docker Registry Secret:**

```bash
# Create registry secret
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=user \
  --docker-password=password \
  --docker-email=user@example.com

# Use in deployment
spec:
  imagePullSecrets:
  - name: regcred
  containers:
  - image: registry.example.com/my-app:1.0
```

**TLS Secret:**

```bash
# Create TLS secret
kubectl create secret tls app-tls \
  --cert=path/to/cert.pem \
  --key=path/to/key.pem

# Use in Ingress
spec:
  tls:
  - hosts:
    - app.example.com
    secretName: app-tls
```

**Secret Usage in Pod:**

```yaml
spec:
  containers:
  - name: app
    env:
    # From secret
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
    
    volumeMounts:
    - name: secret-files
      mountPath: /secrets
  
  volumes:
  - name: secret-files
    secret:
      secretName: db-secret
      defaultMode: 0400  # Read-only
```

**Secret CLI:**

```bash
# Create secret
kubectl create secret generic db-secret \
  --from-literal=password=MySecurePassword123!

# View secret (encoded)
kubectl get secret db-secret -o yaml

# Decode secret
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 --decode

# Edit secret
kubectl edit secret db-secret

# Delete secret
kubectl delete secret db-secret
```

**Secret Encryption at Rest:**

```yaml
# In kube-apiserver config
---
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: $(echo -n 'my-secret-key-32-chars-minimum!' | base64)
  - identity: {}
```

**Best Practices:**
- ✅ Encrypt secrets at rest
- ✅ Use external secret managers (HashiCorp Vault, AWS Secrets Manager)
- ✅ Restrict secret access via RBAC
- ✅ Use Service Account tokens for authentication
- ✅ Rotate secrets regularly
- ✅ Never commit secrets to git
- ✅ Use sealed-secrets or external-secrets operator
- ❌ Don't store secrets in ConfigMaps
- ❌ Don't log secrets
- ❌ Don't use default secret encryption

---

## Q20: What is RBAC and how do you implement it?

**Answer:**
RBAC (Role-Based Access Control) manages who can access what in Kubernetes.

**RBAC Components:**

**1. ServiceAccount: Identity**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
  namespace: production
```

**2. Role: Permissions**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]

- apiGroups: [""]
  resources: ["pods/log"]
  verbs: ["get"]

- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "patch"]
  resourceNames: ["web-app"]  # Specific resource
```

**3. RoleBinding: Link ServiceAccount to Role**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: production
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
subjects:
- kind: ServiceAccount
  name: app-sa
  namespace: production
```

**ClusterRole & ClusterRoleBinding (Cluster-wide):**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cluster-admin
rules:
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: User
  name: admin@example.com
  apiGroup: rbac.authorization.k8s.io
```

**RBAC Examples:**

**Read-Only Access:**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: viewer
rules:
- apiGroups: [""]
  resources: ["pods", "services", "endpoints"]
  verbs: ["get", "list"]

- apiGroups: ["apps"]
  resources: ["deployments", "statefulsets"]
  verbs: ["get", "list"]
```

**Pod Debugging Access:**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: debugger
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log", "pods/exec"]
  verbs: ["get", "list", "create"]

- apiGroups: [""]
  resources: ["pods/portforward"]
  verbs: ["create"]
```

**Pod Creation Access:**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-creator
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["create", "delete", "get", "list"]

- apiGroups: [""]
  resources: ["pods/exec"]
  verbs: ["create"]

- apiGroups: [""]
  resources: ["configmaps", "secrets"]
  verbs: ["get"]
```

**Using ServiceAccount in Pod:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  template:
    spec:
      serviceAccountName: app-sa
      containers:
      - name: app
        image: my-app:1.0
        volumeMounts:
        - name: token
          mountPath: /var/run/secrets/kubernetes.io/serviceaccount
      
      volumes:
      - name: token
        projected:
          sources:
          - serviceAccountToken:
              path: token
              expirationSeconds: 3600
```

**RBAC in Pod (kubectl access):**

```bash
# Inside pod, read token
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)

# Use kubectl in pod
kubectl --token=$TOKEN --ca-file=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
  get pods

# Or Python client
from kubernetes import client, config

config.load_incluster_config()  # Loads ServiceAccount token
v1 = client.CoreV1Api()
pods = v1.list_pod_for_all_namespaces()
```

**RBAC Management:**

```bash
# View ClusterRoles
kubectl get clusterroles

# View Roles
kubectl get roles -A

# View RoleBindings
kubectl get rolebindings -A

# Create role
kubectl create role pod-reader \
  --verb=get,list \
  --resource=pods

# Create rolebinding
kubectl create rolebinding pod-reader-binding \
  --clusterrole=pod-reader \
  --serviceaccount=default:default

# Check permissions (can-i)
kubectl auth can-i get pods --as=system:serviceaccount:default:default

# Verbose permission check
kubectl auth can-i get pods --as=system:serviceaccount:default:default --all-namespaces
```

**Predefined Cluster Roles:**

| ClusterRole | Purpose |
|-------------|---------|
| admin | Full admin access to namespace |
| edit | Write access (no RBAC) |
| view | Read-only access |
| cluster-admin | Full cluster admin |

**Best Practices:**
- ✅ Use least privilege principle
- ✅ Create specific roles per team/service
- ✅ Use namespaces for isolation
- ✅ Regularly audit RBAC
- ✅ Use external identity providers (OIDC, AD)
- ✅ Implement pod security policies
- ✅ Monitor kubectl API calls (audit logs)
- ❌ Don't use cluster-admin for apps
- ❌ Don't use default ServiceAccount
- ❌ Don't grant wildcards unless necessary

---

**[Continuing with more Kubernetes topics and other DevOps tools...]**

Due to character limits, let me create additional sections. Would you like me to continue with:

**Kubernetes (Remaining):**
- Q21: Persistent Volumes & Storage
- Q22: Resource Requests/Limits & HPA
- Q23: Helm Package Manager
- Q24: StatefulSets & DaemonSets
- Q25: Kubernetes Operators

**CI/CD Tools:**
- Q26-Q40: Jenkins (Pipelines, Groovy, Plugins)
- Q41-Q55: GitHub Actions & GitLab CI

**IaC Tools:**
- Q56-Q70: Terraform (State, Modules, Workspaces)
- Q71-Q85: Ansible (Playbooks, Roles, Inventory)

**Monitoring & Logging:**
- Q86-Q105: Prometheus, Grafana, AlertManager
- Q106-Q125: ELK Stack (Elasticsearch, Logstash, Kibana)

**Advanced Tools:**
- Q126-Q145: ArgoCD, Vault, Consul, Istio
- Q146-Q160: Kafka, RabbitMQ, Jaeger

Let me know which ones you'd like me to expand, or I can create **all sections in one comprehensive document**! 🚀

Would you like me to:
1. **Complete the Kubernetes section** (Persistent Volumes, HPA, Helm, etc.)?
2. **Add Jenkins CI/CD pipelines** with real examples?
3. **Add Terraform & Ansible** IaC tools?
4. **Add Prometheus/Grafana** monitoring?
5. **Create everything in one massive document**?

Tell me your preference! 📚
