# KServe Interview Preparation Guide

> **Interview Date:** 2 days from now
> **Goal:** Understand KServe for contribution and interview success

---

## 🎯 Quick Summary (30-second pitch)

**KServe** is a Kubernetes-native, CNCF-incubating platform for deploying ML models (both GenAI/LLMs and traditional predictive models) at scale with features like autoscaling, multi-framework support, model explainability, and intelligent routing.

---

## 📋 Interview Cheat Sheet

### Must-Know Facts
- **Project Type:** CNCF Incubating Project
- **Primary Language:** Go (control plane), Python (data plane/runtimes)
- **Main CRD:** InferenceService (ISVC)
- **Architecture:** Control Plane + Data Plane
- **Current Focus:** GenAI/LLM serving (2024-2025 roadmap)

### Key Components
```
┌─────────────────────────────────────────┐
│         CONTROL PLANE                    │
│  ┌──────────┐  ┌──────────┐            │
│  │Controller│  │ Webhook  │            │
│  └──────────┘  └──────────┘            │
└─────────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│          DATA PLANE                      │
│  [Transformer] → [Predictor] → [Explainer]│
│   (optional)      (required)    (optional)│
└─────────────────────────────────────────┘
```

### InferenceService Example (Know This!)
```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: my-sklearn-model
spec:
  predictor:
    sklearn:
      storageUri: "gs://bucket/model"
      runtimeVersion: "0.9.0"
```

---

## 💬 Common Interview Questions & Answers

### 1. "What is KServe?"
**Answer:** 
"KServe is a Kubernetes-native platform for ML model serving that's part of the CNCF ecosystem. It provides a standardized way to deploy both generative AI models like LLMs and traditional predictive models across multiple frameworks including TensorFlow, PyTorch, XGBoost, and scikit-learn. 

What makes it powerful is that it abstracts away infrastructure complexity through the InferenceService CRD, while providing production-ready features like autoscaling with scale-to-zero, model explainability, canary deployments, and intelligent routing between model components."

### 2. "What's the architecture?"
**Answer:**
"KServe follows a control plane and data plane architecture:

**Control Plane:** Manages the lifecycle of InferenceServices using Kubernetes controllers and admission webhooks. When you create an InferenceService CRD, the controller reconciles it and creates underlying Kubernetes resources like Deployments, Services, and Virtual Services.

**Data Plane:** Handles actual inference requests with three components:
- **Predictor** (required): The core model server that runs inference
- **Transformer** (optional): Handles pre/post-processing of requests
- **Explainer** (optional): Provides model explanations

Requests flow through these components in sequence, and KServe handles the routing automatically."

### 3. "Why KServe over alternatives?"
**Answer:**
"KServe stands out for several reasons:

1. **Unified Platform:** Unlike tools that focus on just traditional ML or just LLMs, KServe handles both generative and predictive AI
2. **Framework Agnostic:** One consistent API across TensorFlow, PyTorch, scikit-learn, etc.
3. **Kubernetes-Native:** Leverages Kubernetes primitives for scaling, networking, and security
4. **Production-Ready:** Features like autoscaling, monitoring, explainability, and canary deployments built-in
5. **Strong Community:** CNCF project with wide enterprise adoption and active development
6. **Open Standards:** Uses the Open Inference Protocol for interoperability"

### 4. "What are you most interested in contributing to?"
**Answer Template:**
"I'm particularly excited about [CHOOSE ONE]:

**Option A - GenAI Focus:**
'The LLM serving capabilities. Looking at the 2024-2025 roadmap, I see the team is working on LoRA adapter support, speculative decoding with vLLM, and RAG pipeline orchestration. This aligns perfectly with where the industry is heading, and I'd love to contribute to making KServe the go-to platform for LLM deployment.'

**Option B - Core Infrastructure:**
'Improving the core InferenceService and graduating it to v1. I've worked with Kubernetes controllers before and understand the importance of stable APIs. Contributing to the control plane and helping close the feature gap between RawDeployment and Serverless modes would be valuable.'

**Option C - Python SDK:**
'The Python SDK and model servers. As the SDK moves toward 1.0, there's opportunity to improve observability, standardize model packaging, and enhance the developer experience. I have strong Python background and could contribute here.'

**Option D - Documentation:**
'Documentation and developer experience. I noticed in the roadmap there's work to unify examples and update documentation. Good docs are crucial for adoption, and I enjoy making complex systems accessible to newcomers.'"

### 5. "How does autoscaling work?"
**Answer:**
"KServe supports two autoscaling modes:

**Serverless Mode (with Knative):**
- Uses Knative Pod Autoscaler (KPA) for request-based autoscaling
- Scales to zero when there's no traffic
- Scales based on concurrency targets
- Great for cost optimization on expensive GPU resources

**RawDeployment Mode:**
- Uses Kubernetes HPA (Horizontal Pod Autoscaler)
- Cannot scale to zero
- More predictable latency (no cold starts)
- Better for steady-state workloads

For LLMs specifically, there's ongoing work to support custom metrics-based autoscaling to handle things like token throughput and GPU memory usage."

### 6. "What are ServingRuntimes?"
**Answer:**
"ServingRuntimes define the model server container, protocols, and framework support. They're like templates that specify how models should be served.

There are two types:
- **ClusterServingRuntime:** Available cluster-wide, managed by admins
- **ServingRuntime:** Namespace-scoped, for team-specific customization

KServe provides built-in runtimes for:
- **LLMs:** vLLM, TGI (Text Generation Inference), TensorRT-LLM
- **Traditional ML:** TorchServe, TFServing, Triton, SKLearn, XGBoost

The separation of runtime from the InferenceService allows ops teams to manage infrastructure concerns while data scientists focus on model deployment."

### 7. "What's InferenceGraph?"
**Answer:**
"InferenceGraph is a more advanced CRD that allows you to chain multiple InferenceServices together for complex workflows. Think of it as an orchestration layer for inference pipelines.

Use cases include:
- **RAG (Retrieval-Augmented Generation):** Chain document retrieval → LLM inference
- **Ensembles:** Route to multiple models and aggregate results
- **A/B Testing:** Split traffic between model versions
- **Multi-stage Processing:** Preprocessing → Inference → Postprocessing across different services

It's currently being graduated with improvements for replica control, distributed tracing, and gRPC support."

### 8. "What protocols does KServe support?"
**Answer:**
"KServe supports multiple inference protocols:

**V1 Protocol:**
- REST API with `/predict` and `/explain` endpoints
- Simple JSON request/response
- Good for traditional ML models

**V2 Protocol (Open Inference Protocol):**
- More advanced, supports REST and gRPC
- Better metadata support
- Designed for interoperability across platforms
- Currently being enhanced with batching support

**OpenAI Protocol:**
- For LLM serving
- Compatible with OpenAI API clients
- Supports chat completions, embeddings, etc.
- Makes it easy to swap between providers"

---

## 🔧 Technical Deep-Dive Topics

### CRDs (Custom Resource Definitions)
- **InferenceService:** Main CRD for deploying models
- **ServingRuntime/ClusterServingRuntime:** Define model servers
- **InferenceGraph:** Chain multiple services
- **TrainedModel:** (Being deprecated) Multi-model serving

### Storage Backends Supported
- Amazon S3
- Google Cloud Storage
- Azure Blob Storage
- HTTP/HTTPS
- PVC (Persistent Volume Claims)
- Local filesystem (for development)

### Protocols & Ports
- **8080:** Main inference port
- **8081:** Transformer port
- **8082:** Explainer port
- **9090:** Prometheus metrics

### Key Directories in Repo
```
pkg/
├── apis/               # CRD definitions and types
├── controller/         # Reconciliation logic
│   └── v1beta1/
│       ├── inferenceservice/
│       └── trainedmodel/
├── webhook/           # Admission webhooks
├── agent/             # Storage agent for model downloads
└── credentials/       # Secret management

python/
├── kserve/           # Python SDK
├── huggingfaceserver/
├── sklearnserver/
└── ...               # Other model servers
```

---

## 🚀 2024-2025 Roadmap Highlights

### Top Priorities (Great to Mention!)
1. **GenAI Inference Support** ⭐
   - vLLM speculative decoding
   - LoRA adapters
   - Multi-GPU/multi-host inference
   - RAG/Agent workflows with InferenceGraph
   - LLM Gateway (rate limiting, routing)

2. **Core Graduation to v1**
   - Stabilize InferenceService API
   - Improve Open Inference Protocol
   - Multi-model support improvements

3. **Python SDK 1.0**
   - Standardized model packaging
   - Enhanced observability
   - Batch inference

4. **Security**
   - mTLS with ServiceMesh
   - Better authentication
   - SPIFFE/SPIRE integration

---

## 📚 Key Resources to Mention

### Official Links
- **Website:** https://kserve.github.io/website/
- **GitHub:** https://github.com/kserve/kserve
- **Community:** https://github.com/kserve/community
- **Slack:** CNCF Slack - `#kserve` and `#kserve-contributors`

### Key Documentation Pages
- Control Plane architecture
- Data Plane architecture
- InferenceService API Reference
- Developer Guide
- Contribution Guidelines

---

## 💡 Pro Tips for Interview

### Do's ✅
- **Show enthusiasm** about GenAI/LLM support (current hot topic)
- **Mention CNCF** and production readiness
- **Talk about Kubernetes-native** approach
- **Reference the roadmap** to show you've done research
- **Ask about their use cases** (what models they serve, scale, challenges)
- **Mention specific features** like explainability, canary deployments
- **Know the difference** between Serverless and RawDeployment modes

### Don'ts ❌
- Don't confuse KServe with KubeFlow (KServe can work standalone)
- Don't say you've contributed if you haven't (be honest about learning)
- Don't just talk theory - mention trying examples
- Don't forget to mention it's CNCF (shows you know project maturity)
- Don't compare negatively to other projects without good reasoning

### Smart Questions to Ask Interviewer
1. "What models are you currently serving with KServe?"
2. "Are you using Serverless or RawDeployment mode? Why?"
3. "How are you handling LLM inference? Using vLLM or other runtimes?"
4. "What's your biggest operational challenge with model serving?"
5. "Do you use InferenceGraph for complex workflows?"
6. "How do you handle model versioning and rollouts?"
7. "Are you involved with the KServe community meetings?"

---

## 🎓 Study Plan for Next 2 Days

### Day 1 (Today) - 4 hours
- ✅ Read this guide thoroughly (30 min)
- ✅ Review README.md and ROADMAP.md (done)
- ⏳ Watch a KServe demo video on YouTube (30 min)
- ⏳ Read Control Plane architecture docs (30 min)
- ⏳ Read Data Plane architecture docs (30 min)
- ⏳ Browse pkg/apis/serving/ to see CRD definitions (30 min)
- ⏳ Look at 3-4 example InferenceService YAMLs in docs/samples/ (30 min)
- ⏳ Review recent GitHub issues (good first issue label) (30 min)

### Day 2 (Tomorrow) - 4 hours
- ⏳ Try local setup (kind + KServe quick install) (1 hour)
- ⏳ Deploy sklearn example (30 min)
- ⏳ Browse 2-3 files in pkg/controller/ (45 min)
- ⏳ Read about Python SDK in python/kserve/ (30 min)
- ⏳ Review 2 recent PRs to understand review process (30 min)
- ⏳ Practice explaining KServe out loud (15 min)
- ⏳ Prepare your questions for interviewer (15 min)
- ⏳ Review this cheat sheet (15 min)

---

## 🎤 30-Second Elevator Pitch

"I'm excited about KServe because it solves a critical problem in MLOps - making model deployment simple yet powerful. It's a CNCF project that supports both traditional ML and modern LLMs through a unified Kubernetes-native platform. I particularly appreciate how it abstracts complexity while giving you production features like autoscaling, explainability, and canary deployments out of the box. With the current focus on LLM serving and the roadmap for features like LoRA adapters and RAG workflows, I see huge potential to contribute meaningfully to the project."

---

## 🔑 Key Acronyms to Know

- **ISVC:** InferenceService
- **CRD:** Custom Resource Definition
- **LLM:** Large Language Model
- **RAG:** Retrieval-Augmented Generation
- **HPA:** Horizontal Pod Autoscaler
- **KPA:** Knative Pod Autoscaler
- **CNCF:** Cloud Native Computing Foundation
- **mTLS:** Mutual TLS
- **vLLM:** Optimized LLM inference engine
- **TGI:** Text Generation Inference (HuggingFace)
- **LoRA:** Low-Rank Adaptation (fine-tuning technique)

---

## 📊 Project Stats (Know These!)

- **License:** Apache 2.0
- **Primary Languages:** Go, Python
- **CNCF Status:** Incubating
- **Previous Name:** KFServing (renamed to KServe)
- **Parent Ecosystem:** Can work with Kubeflow or standalone
- **Versions:** Currently v0.15.x, moving toward 1.0

---

## 🎯 Final Prep Checklist

**24 Hours Before Interview:**
- [ ] Review this cheat sheet
- [ ] Practice explaining architecture diagram
- [ ] Have 3 smart questions ready
- [ ] Know your "why KServe" answer
- [ ] Review your contribution interests
- [ ] Get good sleep!

**Day of Interview:**
- [ ] Review key facts (CRDs, architecture, features)
- [ ] Be ready to discuss the roadmap
- [ ] Have examples ready (sklearn, LLM serving)
- [ ] Be honest about learning journey
- [ ] Show enthusiasm!

---

**Good luck! You've got this! 🚀**

Remember: It's okay to say "I don't know, but I'd like to learn about that" - showing curiosity and learning ability is valuable!

