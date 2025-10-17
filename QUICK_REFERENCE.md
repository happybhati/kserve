# KServe Quick Reference Cheat Sheet

> One-page reference for interview and quick lookup 📱

---

## ⚡ 30-Second Pitch

**KServe** is a Kubernetes-native, CNCF-incubating platform for ML model serving that supports both GenAI (LLMs) and traditional predictive models with features like autoscaling, multi-framework support, and model explainability.

---

## 🎯 Key Facts

| **Item** | **Value** |
|----------|-----------|
| **Type** | CNCF Incubating Project |
| **Languages** | Go (control plane), Python (data plane) |
| **Main CRD** | InferenceService (ISVC) |
| **License** | Apache 2.0 |
| **Current Focus** | GenAI/LLM Serving |

---

## 🏗️ Architecture

```
┌─────────────────────────┐
│    CONTROL PLANE        │
│  • Controller           │
│  • Webhook              │
└────────┬────────────────┘
         ▼
┌─────────────────────────┐
│     DATA PLANE          │
│  Transformer → Predictor│
│  (optional)   (required)│
└─────────────────────────┘
```

---

## 📦 Core Components

| **Component** | **Role** | **Required?** |
|---------------|----------|---------------|
| **Predictor** | Model inference | ✅ Yes |
| **Transformer** | Pre/post-processing | ⭕ Optional |
| **Explainer** | Model explanations | ⭕ Optional |

---

## 🚀 Request Flow

```
Client → Ingress → Transformer → Predictor → Explainer → Response
```

---

## 📋 Supported Frameworks

### Traditional ML
- TensorFlow / TensorFlow Serving
- PyTorch / TorchServe
- scikit-learn
- XGBoost
- LightGBM
- ONNX
- PMML

### GenAI/LLMs
- vLLM ⭐
- Hugging Face Transformers
- TGI (Text Generation Inference)
- TensorRT-LLM

---

## 🔧 Key CRDs

1. **InferenceService** - Deploy a model
2. **ServingRuntime** - Namespace-scoped runtime config
3. **ClusterServingRuntime** - Cluster-wide runtime config
4. **InferenceGraph** - Chain multiple services

---

## 📝 Basic InferenceService

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: my-model
spec:
  predictor:
    sklearn:
      storageUri: "gs://bucket/model"
```

---

## 🎮 Common kubectl Commands

```bash
# List InferenceServices
kubectl get inferenceservices
kubectl get isvc

# Describe
kubectl describe isvc <name>

# View logs
kubectl logs -l serving.kserve.io/inferenceservice=<name>

# Delete
kubectl delete isvc <name>

# Get runtimes
kubectl get clusterservingruntimes
```

---

## 🔄 Autoscaling Modes

### Serverless (with Knative)
- ✅ Scale to zero
- ✅ Request-based
- ❌ Cold start latency
- **Use for:** Cost optimization

### RawDeployment (with HPA)
- ✅ No cold starts
- ✅ CPU/memory-based
- ❌ Cannot scale to zero
- **Use for:** Predictable latency

---

## 🌐 Protocols

| **Protocol** | **Type** | **Use Case** |
|--------------|----------|--------------|
| **V1** | REST | Traditional ML |
| **V2** | REST/gRPC | Open Inference Protocol |
| **OpenAI** | REST | LLM serving |

---

## 💾 Storage Backends

- Amazon S3
- Google Cloud Storage (GCS)
- Azure Blob Storage
- Persistent Volume Claims (PVC)
- HTTP/HTTPS
- Local filesystem (dev only)

---

## 🚀 2024-2025 Roadmap Priorities

1. **GenAI/LLM Support** ⭐
   - vLLM optimization
   - LoRA adapters
   - Multi-GPU inference
   - RAG workflows

2. **Core to v1 (Stable)**
   - InferenceService GA
   - Open Inference Protocol

3. **Python SDK 1.0**
   - Model packaging
   - Observability

4. **Security**
   - mTLS
   - Better auth

---

## 📊 Ports

| **Port** | **Purpose** |
|----------|-------------|
| 8080 | Predictor |
| 8081 | Transformer |
| 8082 | Explainer |
| 9090 | Metrics |

---

## 🎤 Interview Questions Quick Answers

### "What is KServe?"
Kubernetes-native platform for ML model serving. CNCF project. Supports GenAI + predictive AI.

### "Why KServe?"
- Unified platform (LLMs + traditional ML)
- Framework agnostic
- Production-ready (autoscaling, monitoring)
- Strong community (CNCF)

### "Architecture?"
Control plane (lifecycle management) + Data plane (inference serving).

### "Autoscaling?"
Two modes: Serverless (KPA, scale-to-zero) or RawDeployment (HPA, always running).

---

## 🔑 Key Acronyms

- **ISVC:** InferenceService
- **CRD:** Custom Resource Definition
- **LLM:** Large Language Model
- **RAG:** Retrieval-Augmented Generation
- **HPA:** Horizontal Pod Autoscaler
- **KPA:** Knative Pod Autoscaler
- **CNCF:** Cloud Native Computing Foundation

---

## 🎯 Deployment Strategies

| **Strategy** | **Traffic Split** |
|--------------|-------------------|
| **Blue-Green** | 0% → 100% instant |
| **Canary** | Gradual: 20→50→80→100% |
| **Shadow** | Mirror traffic, no response |

---

## 🔍 Debugging Commands

```bash
# Check events
kubectl get events | grep <isvc-name>

# Check pod status
kubectl get pods -l serving.kserve.io/inferenceservice=<name>

# View controller logs
kubectl logs -n kserve -l control-plane=kserve-controller-manager

# Describe for details
kubectl describe isvc <name>
```

---

## 📂 Key Code Locations

```
pkg/
├── apis/serving/v1beta1/    # CRD definitions
├── controller/              # Control plane logic
├── webhook/                 # Admission webhooks
└── agent/                   # Storage agent

python/
├── kserve/                  # Python SDK
├── huggingfaceserver/       # HF runtime
└── sklearnserver/           # Sklearn runtime
```

---

## 🔗 Essential Links

- **Website:** https://kserve.github.io/website/
- **GitHub:** https://github.com/kserve/kserve
- **Slack:** CNCF `#kserve` & `#kserve-contributors`
- **Community:** https://github.com/kserve/community

---

## ✅ Pre-Interview Checklist

- [ ] Know the 30-second pitch
- [ ] Can explain architecture
- [ ] Know current roadmap focus (GenAI)
- [ ] Can name 5+ supported frameworks
- [ ] Understand autoscaling modes
- [ ] Have 3 questions ready
- [ ] Mention CNCF!

---

## 💡 Smart Questions to Ask

1. "What models are you serving with KServe?"
2. "Using Serverless or RawDeployment mode?"
3. "How are you handling LLM inference?"
4. "What's your biggest operational challenge?"
5. "Are you involved with KServe community?"

---

## 🎓 What to Emphasize

✅ **DO:**
- Mention CNCF (shows maturity)
- Talk about GenAI/LLM focus
- Show enthusiasm
- Reference roadmap
- Ask about their use cases

❌ **DON'T:**
- Confuse with Kubeflow
- Claim false experience
- Forget to mention production features

---

## 🚀 Success Formula

**Knowledge** (guides) + **Enthusiasm** + **Honesty** = Interview Success!

---

*Keep this handy on your phone! 📱*
*Review 1 hour before interview*
*You've got this! 🌟*

