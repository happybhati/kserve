# KServe Architecture Visual Guide

> Visual representations to help understand KServe's architecture for interviews

---

## 🏗️ High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         KUBERNETES CLUSTER                           │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                    CONTROL PLANE                              │  │
│  │  ┌─────────────────┐  ┌──────────────┐  ┌────────────────┐  │  │
│  │  │    KServe       │  │   Admission  │  │   ConfigMaps   │  │  │
│  │  │   Controller    │  │   Webhooks   │  │   & Secrets    │  │  │
│  │  │   Manager       │  │              │  │                │  │  │
│  │  │                 │  │  • Mutator   │  │ • Runtimes     │  │  │
│  │  │ • Reconcile     │  │  • Validator │  │ • Credentials  │  │  │
│  │  │ • Create K8s    │  │              │  │                │  │  │
│  │  │   Resources     │  │              │  │                │  │  │
│  │  └─────────────────┘  └──────────────┘  └────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                  │                                   │
│                                  ▼                                   │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                       DATA PLANE                              │  │
│  │                                                                │  │
│  │   ┏━━━━━━━━━━━━━┓    ┏━━━━━━━━━━━━━┓    ┏━━━━━━━━━━━━━━┓   │  │
│  │   ┃ Transformer ┃ ➜  ┃  Predictor  ┃ ➜  ┃  Explainer   ┃   │  │
│  │   ┃  (Optional) ┃    ┃ (Required)  ┃    ┃  (Optional)  ┃   │  │
│  │   ┗━━━━━━━━━━━━━┛    ┗━━━━━━━━━━━━━┛    ┗━━━━━━━━━━━━━━┛   │  │
│  │        │                    │                    │             │  │
│  │   Pre-process          Inference          Model Explanation   │  │
│  │   Transform            Prediction          Feature Attribution│  │
│  │                                                                │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                    SUPPORTING COMPONENTS                      │  │
│  │                                                                │  │
│  │  • Istio/Knative (Traffic Management & Autoscaling)          │  │
│  │  • Storage Agent (Download models from S3/GCS/Azure/PVC)     │  │
│  │  • Prometheus (Metrics Collection)                            │  │
│  │  • Cert Manager (TLS Certificates)                            │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 InferenceService Lifecycle

```
┌──────────────────────────────────────────────────────────────────┐
│                   USER CREATES INFERENCESERVICE                   │
└───────────────────────────────┬──────────────────────────────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │  Admission Webhook  │
                     │  • Validates spec   │
                     │  • Sets defaults    │
                     │  • Injects values   │
                     └──────────┬──────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │  KServe Controller  │
                     │  Reconcile Loop:    │
                     │  1. Get ISVC spec   │
                     │  2. Create/Update:  │
                     │     • Deployment    │
                     │     • Service       │
                     │     • VirtualService│
                     │  3. Update status   │
                     └──────────┬──────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │  Pod Creation       │
                     │  Init Container:    │
                     │  • Storage agent    │
                     │  • Downloads model  │
                     └──────────┬──────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │  Model Server Start │
                     │  • Load model       │
                     │  • Start HTTP/gRPC  │
                     │  • Health checks    │
                     └──────────┬──────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │   READY TO SERVE    │
                     │  Status: Ready=True │
                     └─────────────────────┘
```

---

## 🌐 Request Flow (Data Plane)

```
                        ┌─────────────────┐
                        │   Client App    │
                        │  (curl, SDK,    │
                        │   application)  │
                        └────────┬────────┘
                                 │
                                 │ HTTP/gRPC Request
                                 │ (with inference data)
                                 ▼
┌────────────────────────────────────────────────────────────┐
│                    Ingress Gateway                          │
│             (Istio/LoadBalancer/NodePort)                   │
│  • Routes based on Host header                              │
│  • TLS termination                                          │
│  • Authentication (optional)                                │
└───────────────────────────┬────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────┐
│                  VirtualService/Route                       │
│  • Traffic splitting (canary)                               │
│  • Header-based routing                                     │
│  • Timeout/retry policies                                   │
└───────────────────────────┬────────────────────────────────┘
                            │
                            ▼
               ┌────────────────────────┐
               │ Transformer Component  │ (Optional)
               │                        │
               │ • Pre-process input    │
               │ • Feature engineering  │
               │ • Data transformation  │
               │ • Custom logic         │
               └────────┬───────────────┘
                        │
                        │ Transformed data
                        ▼
               ┌────────────────────────┐
               │  Predictor Component   │ (Required)
               │                        │
               │ • Load model           │
               │ • Run inference        │
               │ • Return predictions   │
               │                        │
               │ Frameworks:            │
               │ • TensorFlow Serving   │
               │ • TorchServe           │
               │ • Triton               │
               │ • SKLearn Server       │
               │ • vLLM (for LLMs)      │
               └────────┬───────────────┘
                        │
                        │ Predictions
                        ▼
               ┌────────────────────────┐
               │  Explainer Component   │ (Optional)
               │                        │
               │ • Generate explanation │
               │ • Feature importance   │
               │ • SHAP/LIME values     │
               └────────┬───────────────┘
                        │
                        ▼
                ┌──────────────────┐
                │   Response to    │
                │   Client         │
                │                  │
                │ {predictions: ...│
                │  explanations:...}│
                └──────────────────┘
```

---

## 📦 Model Storage Flow

```
┌─────────────────────────────────────────────────────────┐
│            Model Storage Locations                       │
│                                                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │
│  │    S3    │ │   GCS    │ │  Azure   │ │   PVC    │  │
│  │  Bucket  │ │  Bucket  │ │   Blob   │ │ Volume   │  │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘  │
│       │            │            │            │         │
└───────┼────────────┼────────────┼────────────┼─────────┘
        │            │            │            │
        └────────────┴────────────┴────────────┘
                       │
                       │ Downloads during
                       │ init container
                       ▼
        ┌──────────────────────────────────┐
        │    Storage Initializer           │
        │    (Init Container)              │
        │                                  │
        │  • Reads storageUri              │
        │  • Authenticates with provider   │
        │  • Downloads model files         │
        │  • Places in shared volume       │
        │  • Exit when complete            │
        └────────────┬─────────────────────┘
                     │
                     │ Shared EmptyDir
                     │ Volume: /mnt/models
                     ▼
        ┌──────────────────────────────────┐
        │    Model Server Container        │
        │                                  │
        │  • Reads from /mnt/models        │
        │  • Loads model into memory       │
        │  • Starts serving                │
        └──────────────────────────────────┘
```

---

## 🔀 InferenceGraph Architecture

```
                    ┌──────────────────┐
                    │   Client Request │
                    └────────┬─────────┘
                             │
                             ▼
        ┌────────────────────────────────────────┐
        │         InferenceGraph Router          │
        │  • Evaluates routing rules             │
        │  • Manages node dependencies           │
        │  • Handles request/response flow       │
        └──────┬────────────┬────────────────────┘
               │            │
    ┌──────────┘            └──────────┐
    │                                   │
    ▼                                   ▼
┌───────────────┐               ┌──────────────┐
│  Node: RAG    │               │ Node: LLM    │
│  (Retrieval)  │──────────────▶│ (Generate)   │
└───────────────┘               └──────┬───────┘
                                       │
                                       ▼
                               ┌───────────────┐
                               │   Response    │
                               └───────────────┘

Example Use Cases:
┌────────────────────────────────────────────────────────┐
│ 1. Ensemble: Multiple models → Voting aggregator       │
│ 2. RAG Pipeline: Embedding → Retrieval → LLM          │
│ 3. A/B Testing: Traffic split between versions         │
│ 4. Sequential: Preprocessing → Inference → Postprocess │
│ 5. Conditional: Route based on input characteristics   │
└────────────────────────────────────────────────────────┘
```

---

## 🎯 ServingRuntime Hierarchy

```
┌──────────────────────────────────────────────────────────────┐
│                  ClusterServingRuntime                        │
│                  (Cluster-wide, Admin managed)                │
│                                                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  sklearn-   │  │  pytorch-   │  │   vllm-     │         │
│  │  runtime    │  │  runtime    │  │   runtime   │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└──────────────────────────────────────────────────────────────┘
                          │
                          │ Can be overridden by
                          ▼
┌──────────────────────────────────────────────────────────────┐
│                    ServingRuntime                             │
│               (Namespace-scoped, Team managed)                │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  custom-sklearn-runtime (namespace: data-science)   │    │
│  │  • Custom image with specific libraries              │    │
│  │  • Team-specific configurations                      │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
                          │
                          │ Referenced by
                          ▼
┌──────────────────────────────────────────────────────────────┐
│                   InferenceService                            │
│                                                               │
│  apiVersion: serving.kserve.io/v1beta1                       │
│  kind: InferenceService                                      │
│  spec:                                                        │
│    predictor:                                                │
│      model:                                                  │
│        modelFormat: sklearn                                  │
│        runtime: custom-sklearn-runtime                       │
│        storageUri: s3://bucket/model                         │
└──────────────────────────────────────────────────────────────┘

Runtime Specification includes:
┌─────────────────────────────────────────────────────────────┐
│ • supportedModelFormats: [sklearn, pytorch, tensorflow]     │
│ • container image: gcr.io/kserve/sklearnserver:v0.15.0     │
│ • protocols: [v1, v2]                                       │
│ • resources: (CPU/memory/GPU requirements)                  │
│ • environment variables                                      │
│ • arguments and commands                                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 Autoscaling Mechanisms

### Serverless Mode (with Knative)
```
┌─────────────────────────────────────────────────────────┐
│              Knative Pod Autoscaler (KPA)               │
│                                                          │
│  Metrics: Request concurrency                           │
│  Target: 100 concurrent requests per pod                │
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │ Incoming Requests                               │    │
│  │    ↓                                           │    │
│  │  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐          │    │
│  │  │ Pod │  │ Pod │  │ Pod │  │ Pod │          │    │
│  │  │  1  │  │  2  │  │  3  │  │  n  │          │    │
│  │  └─────┘  └─────┘  └─────┘  └─────┘          │    │
│  │                                                │    │
│  │  Scale Up: if avg concurrency > target        │    │
│  │  Scale Down: if avg concurrency < target      │    │
│  │  Scale to Zero: after 60s of no traffic       │    │
│  └────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘

Timeline:
┌───────┬───────┬───────┬───────┬───────┬──────────┐
│ 0s    │ 10s   │ 30s   │ 60s   │ 120s  │ 180s     │
├───────┼───────┼───────┼───────┼───────┼──────────┤
│ 3 pods│ 5 pods│ 8 pods│ 4 pods│ 1 pod │ 0 pods   │
│ High  │ High  │ Medium│ Low   │ No    │ Scaled   │
│ Load  │ Load  │ Load  │ Load  │ Load  │ to Zero  │
└───────┴───────┴───────┴───────┴───────┴──────────┘
```

### RawDeployment Mode (with HPA)
```
┌─────────────────────────────────────────────────────────┐
│       Horizontal Pod Autoscaler (HPA)                   │
│                                                          │
│  Metrics: CPU, Memory, Custom (from Prometheus)         │
│  Target: 80% CPU utilization                            │
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │ Resource Usage                                 │    │
│  │    ↓                                           │    │
│  │  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐          │    │
│  │  │ Pod │  │ Pod │  │ Pod │  │ Pod │          │    │
│  │  │  1  │  │  2  │  │  3  │  │  n  │          │    │
│  │  └─────┘  └─────┘  └─────┘  └─────┘          │    │
│  │                                                │    │
│  │  Scale Up: if avg CPU > 80%                   │    │
│  │  Scale Down: if avg CPU < 80%                 │    │
│  │  Min Replicas: 1 (cannot scale to zero)       │    │
│  └────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘

Note: More predictable latency (no cold starts)
      but higher cost (always running)
```

---

## 🔐 Security Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Security Layers                          │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │ 1. Network Layer (Service Mesh - Istio)           │    │
│  │    • mTLS between services                         │    │
│  │    • Network policies                              │    │
│  │    • Traffic encryption                            │    │
│  └────────────────────────────────────────────────────┘    │
│                         ↓                                    │
│  ┌────────────────────────────────────────────────────┐    │
│  │ 2. Authentication & Authorization                  │    │
│  │    • RequestAuthentication (JWT)                   │    │
│  │    • AuthorizationPolicy (RBAC)                    │    │
│  │    • ServiceAccount tokens                         │    │
│  └────────────────────────────────────────────────────┘    │
│                         ↓                                    │
│  ┌────────────────────────────────────────────────────┐    │
│  │ 3. Secrets Management                              │    │
│  │    • Kubernetes Secrets for credentials            │    │
│  │    • Storage credentials injection                 │    │
│  │    • Service Account annotations                   │    │
│  └────────────────────────────────────────────────────┘    │
│                         ↓                                    │
│  ┌────────────────────────────────────────────────────┐    │
│  │ 4. Admission Control                               │    │
│  │    • Webhook validates requests                    │    │
│  │    • Policy enforcement                            │    │
│  │    • Resource quotas                               │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔍 Monitoring & Observability

```
┌──────────────────────────────────────────────────────────────┐
│                      Observability Stack                      │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │            InferenceService Pods                     │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐          │    │
│  │  │   Pod 1  │  │   Pod 2  │  │   Pod n  │          │    │
│  │  │          │  │          │  │          │          │    │
│  │  │ :9090 ───────▶ Metrics Endpoint                  │    │
│  │  └──────────┘  └──────────┘  └──────────┘          │    │
│  └───────────────────────┬──────────────────────────────┘    │
│                          │                                    │
│                          ▼                                    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Prometheus                              │    │
│  │  • Scrapes metrics every 15s                        │    │
│  │  • Stores time-series data                          │    │
│  │  • Provides PromQL query language                   │    │
│  │                                                      │    │
│  │  Metrics Collected:                                 │    │
│  │  • request_count                                    │    │
│  │  • request_latency_ms                               │    │
│  │  • model_load_time                                  │    │
│  │  • inference_time                                   │    │
│  └──────────────────┬───────────────────────────────────┘    │
│                     │                                         │
│                     ▼                                         │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Grafana                                 │    │
│  │  • Visualize metrics                                │    │
│  │  • Create dashboards                                │    │
│  │  • Set up alerts                                    │    │
│  │                                                      │    │
│  │  Dashboards:                                        │    │
│  │  • Request rate by model                            │    │
│  │  • Latency percentiles (p50, p90, p99)             │    │
│  │  • Error rates                                      │    │
│  │  • Pod scaling events                               │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Distributed Tracing (Jaeger)            │    │
│  │  • Trace requests across components                 │    │
│  │  • Visualize latency breakdown                      │    │
│  │  • Debug performance issues                         │    │
│  │                                                      │    │
│  │  Trace Flow:                                        │    │
│  │  Gateway→Transformer→Predictor→Explainer→Response  │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Logging (ElasticSearch/Loki)            │    │
│  │  • Centralized log aggregation                      │    │
│  │  • Search and filter logs                           │    │
│  │  • Correlate with traces                            │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

---

## 🚀 Deployment Strategies

### 1. Blue-Green Deployment
```
Initial State (Blue):
┌──────────────┐
│  Version 1   │ ◀─── 100% traffic
│  (Blue)      │
└──────────────┘

Deploy Green:
┌──────────────┐       ┌──────────────┐
│  Version 1   │       │  Version 2   │
│  (Blue)      │ ◀100% │  (Green)     │ ◀0%
└──────────────┘       └──────────────┘

Switch Traffic:
┌──────────────┐       ┌──────────────┐
│  Version 1   │       │  Version 2   │
│  (Blue)      │ ◀0%   │  (Green)     │ ◀100%
└──────────────┘       └──────────────┘

Decommission Blue:
                        ┌──────────────┐
                        │  Version 2   │ ◀100%
                        │  (Green)     │
                        └──────────────┘
```

### 2. Canary Deployment
```
spec:
  predictor:
    canaryTrafficPercent: 20  # Start with 20%
    model: ...

┌──────────────┐       ┌──────────────┐
│  Version 1   │       │  Version 2   │
│  (Stable)    │ ◀80%  │  (Canary)    │ ◀20%
└──────────────┘       └──────────────┘

Gradually increase canary:
20% → 50% → 80% → 100%

If issues detected: rollback to 0%
```

### 3. Shadow Deployment
```
Production Traffic
        │
        ├──────────────────┐
        │                  │
        ▼                  ▼
┌──────────────┐    ┌──────────────┐
│  Production  │    │   Shadow     │
│   Model      │    │   Model      │
│              │    │ (logged only)│
│ Returns to   │    │ No response  │
│ client       │    │ to client    │
└──────────────┘    └──────────────┘
```

---

## 📋 Component Interaction Matrix

```
┌───────────────┬──────────┬──────────┬──────────┬──────────┐
│               │Controller│ Webhook  │Predictor │Transformer│
├───────────────┼──────────┼──────────┼──────────┼──────────┤
│ Controller    │    -     │  Calls   │ Creates  │ Creates  │
├───────────────┼──────────┼──────────┼──────────┼──────────┤
│ Webhook       │  None    │    -     │ Mutates  │ Mutates  │
├───────────────┼──────────┼──────────┼──────────┼──────────┤
│ Predictor     │ Updates  │  None    │    -     │ Receives │
│               │ Status   │          │          │   from   │
├───────────────┼──────────┼──────────┼──────────┼──────────┤
│ Transformer   │ Updates  │  None    │  Sends   │    -     │
│               │ Status   │          │   to     │          │
└───────────────┴──────────┴──────────┴──────────┴──────────┘
```

---

## 🎓 For Your Interview: Key Diagrams to Remember

### 1. **Core Architecture**: Control Plane + Data Plane
### 2. **Request Flow**: Client → Ingress → Transformer → Predictor → Explainer
### 3. **Lifecycle**: User creates ISVC → Webhook → Controller → Deployment → Ready
### 4. **Autoscaling**: KPA (serverless) vs HPA (raw deployment)

**Practice drawing these on a whiteboard or paper!**

---

## ✅ Visual Understanding Checklist

- [ ] Can draw the high-level architecture from memory
- [ ] Can explain the request flow with arrows
- [ ] Understand the lifecycle of an InferenceService
- [ ] Know where models are stored and how they're loaded
- [ ] Can explain the difference between serverless and raw deployment
- [ ] Understand how InferenceGraph chains services
- [ ] Know the role of each component (controller, webhook, predictor, etc.)

---

**Use these diagrams during your interview to visualize concepts! 📊**

