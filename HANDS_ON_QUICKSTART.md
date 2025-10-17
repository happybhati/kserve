# KServe Hands-On Quick Start Guide

> Practical commands and examples to get hands-on experience before your interview

---

## 🚀 Local Setup (30 minutes)

### Prerequisites Check
```bash
# Check required tools
docker --version          # Should be 20.x or higher
kubectl version --client  # Should be 1.25+
go version               # Should be 1.24.1+

# Install kind (Kubernetes in Docker) if not installed
brew install kind        # macOS
# or
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-darwin-arm64  # for Apple Silicon
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

### Quick KServe Installation
```bash
# Create a kind cluster
kind create cluster --name kserve-demo

# Install KServe (Quick Install Script)
curl -s "https://raw.githubusercontent.com/kserve/kserve/release-0.15/hack/quick_install.sh" | bash

# Verify installation
kubectl get pods -n kserve

# Expected output: kserve-controller-manager pod running
```

---

## 📝 Example 1: Deploy a Scikit-Learn Model (Simple)

### Step 1: Create InferenceService
```bash
# Create a simple sklearn inference service
cat <<EOF | kubectl apply -f -
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-iris
spec:
  predictor:
    sklearn:
      storageUri: gs://kfserving-examples/models/sklearn/1.0/model
EOF
```

### Step 2: Check Status
```bash
# Watch the InferenceService creation
kubectl get inferenceservices sklearn-iris -w

# Check detailed status
kubectl describe inferenceservice sklearn-iris

# Wait for READY=True
kubectl get isvc sklearn-iris

# Expected output:
# NAME           URL                                      READY   PREV   LATEST
# sklearn-iris   http://sklearn-iris.default.example.com   True           100
```

### Step 3: Test Inference
```bash
# Get the service hostname
SERVICE_HOSTNAME=$(kubectl get inferenceservice sklearn-iris -o jsonpath='{.status.url}' | cut -d "/" -f 3)

# Determine ingress (for quick install, usually uses istio)
kubectl get svc istio-ingressgateway -n istio-system

# Create test input
cat > iris-input.json <<EOF
{
  "instances": [
    [6.8, 2.8, 4.8, 1.4],
    [6.0, 3.4, 4.5, 1.6]
  ]
}
EOF

# Make prediction
INGRESS_HOST=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].port}')

curl -v -H "Host: ${SERVICE_HOSTNAME}" \
  http://${INGRESS_HOST}:${INGRESS_PORT}/v1/models/sklearn-iris:predict \
  -d @./iris-input.json

# Expected response:
# {"predictions": [1, 1]}
```

### Step 4: Observe Autoscaling
```bash
# Check initial replicas
kubectl get pods -l serving.kserve.io/inferenceservice=sklearn-iris

# After 60 seconds of no traffic, should scale to zero
watch kubectl get pods -l serving.kserve.io/inferenceservice=sklearn-iris

# Send another request - watch it scale up
curl -H "Host: ${SERVICE_HOSTNAME}" \
  http://${INGRESS_HOST}:${INGRESS_PORT}/v1/models/sklearn-iris:predict \
  -d @./iris-input.json
```

---

## 📝 Example 2: Deploy with Transformer (Advanced)

```bash
# Create InferenceService with transformer
cat <<EOF | kubectl apply -f -
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-iris-transformer
spec:
  predictor:
    sklearn:
      storageUri: gs://kfserving-examples/models/sklearn/1.0/model
  transformer:
    containers:
    - image: kfserving/image-transformer:latest
      name: kserve-container
      args:
      - --model_name=sklearn-iris-transformer
EOF

# Check both predictor and transformer pods
kubectl get pods -l serving.kserve.io/inferenceservice=sklearn-iris-transformer
```

---

## 📝 Example 3: Explore Custom ServingRuntime

```bash
# View existing ClusterServingRuntimes
kubectl get clusterservingruntimes

# Describe the sklearn runtime
kubectl describe clusterservingruntime sklearn-runtime

# See what's in a runtime definition
kubectl get clusterservingruntime sklearn-runtime -o yaml
```

---

## 🔍 Exploring the Codebase

### Navigate Key Files
```bash
cd /Users/hbhati/open-source/kserve

# 1. See CRD definitions (Important!)
code pkg/apis/serving/v1beta1/inferenceservice_types.go
# Look for: InferenceServiceSpec, PredictorSpec, TransformerSpec

# 2. See the main controller
code pkg/controller/v1beta1/inferenceservice/controller.go
# Look for: Reconcile function

# 3. See webhook validation
code pkg/webhook/admission/pod/inferenceservice_mutator.go

# 4. Browse Python SDK structure
ls -la python/kserve/kserve/
# Key files: model.py, model_server.py, protocol/
```

### Find Contribution Opportunities
```bash
# Good first issues
open "https://github.com/kserve/kserve/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22"

# Help wanted issues  
open "https://github.com/kserve/kserve/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22"

# Search for TODO comments in code
grep -r "TODO" pkg/ | head -20
```

---

## 🧪 Development Environment Setup

### Setup for Go Development
```bash
cd /Users/hbhati/open-source/kserve

# Install development dependencies
make install-dev-deps

# Generate code (after making changes)
make generate

# Run tests
make test

# Run specific controller tests
go test ./pkg/controller/v1beta1/inferenceservice/... -v

# Build the controller
make manager

# Check formatting
go fmt ./...
go vet ./...
```

### Setup for Python Development
```bash
cd /Users/hbhati/open-source/kserve/python/kserve

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install in development mode
pip install -e .
pip install -r requirements.txt

# Run Python tests
pytest kserve/test/

# Check formatting
black --check kserve/
flake8 kserve/
```

---

## 📊 Useful kubectl Commands

### InferenceService Management
```bash
# List all InferenceServices
kubectl get inferenceservices
kubectl get isvc  # short form

# Detailed view
kubectl describe isvc <name>

# Get YAML
kubectl get isvc <name> -o yaml

# View logs
kubectl logs -l serving.kserve.io/inferenceservice=<name> -c kserve-container

# Delete
kubectl delete isvc <name>
```

### ServingRuntime Management
```bash
# List cluster runtimes
kubectl get clusterservingruntimes
kubectl get csr  # short form

# List namespace runtimes
kubectl get servingruntimes -n <namespace>

# View details
kubectl describe clusterservingruntime <name>
```

### Debug Commands
```bash
# Check events
kubectl get events --sort-by='.lastTimestamp' | grep <isvc-name>

# Check pod status
kubectl get pods -l serving.kserve.io/inferenceservice=<name>

# Exec into pod
kubectl exec -it <pod-name> -c kserve-container -- /bin/bash

# View all KServe resources
kubectl api-resources | grep kserve
```

---

## 🎨 Understanding the Code Structure

### InferenceService Reconciliation Flow
```
1. User creates InferenceService CRD
   ↓
2. Webhook validates and mutates the spec
   ↓
3. Controller receives event
   ↓
4. Controller reconciles:
   - Creates/Updates Deployment
   - Creates/Updates Service
   - Creates/Updates VirtualService (if using Istio)
   - Updates status
   ↓
5. Model server pod starts
   - Agent downloads model from storage
   - Model server loads model
   - Ready to serve
```

### Key Files to Read (Ordered by Priority)
1. `pkg/apis/serving/v1beta1/inferenceservice_types.go` - Data structures
2. `pkg/controller/v1beta1/inferenceservice/reconcilers/ingress/ingress_reconciler.go` - Ingress setup
3. `pkg/controller/v1beta1/inferenceservice/reconcilers/service/service_reconciler.go` - Service creation
4. `pkg/webhook/admission/pod/inferenceservice_mutator.go` - Default values
5. `python/kserve/kserve/model.py` - Python SDK model interface

---

## 🔬 Try These Experiments

### Experiment 1: Scale Behavior
```bash
# Deploy a model
kubectl apply -f docs/samples/v1beta1/sklearn/v1/sklearn.yaml

# Watch pods
watch kubectl get pods

# Generate continuous traffic to prevent scale-down
while true; do
  curl -H "Host: ${SERVICE_HOSTNAME}" \
    http://${INGRESS_HOST}:${INGRESS_PORT}/v1/models/sklearn-iris:predict \
    -d @./iris-input.json
  sleep 5
done

# In another terminal, watch HPA
kubectl get hpa -w
```

### Experiment 2: Canary Deployment
```bash
# Create initial version
cat <<EOF | kubectl apply -f -
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: canary-demo
spec:
  predictor:
    sklearn:
      storageUri: gs://kfserving-examples/models/sklearn/1.0/model
EOF

# Update with canary traffic split
cat <<EOF | kubectl apply -f -
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: canary-demo
spec:
  predictor:
    canaryTrafficPercent: 20
    sklearn:
      storageUri: gs://kfserving-examples/models/sklearn/1.0/model
EOF

# Check traffic split
kubectl get isvc canary-demo -o jsonpath='{.status.components.predictor}'
```

### Experiment 3: Browse Real Examples
```bash
# Look at example YAMLs
ls docs/samples/v1beta1/

# Try different frameworks
ls docs/samples/v1beta1/sklearn/
ls docs/samples/v1beta1/pytorch/
ls docs/samples/v1beta1/huggingface/

# Read an LLM example
cat docs/samples/v1beta1/huggingface/huggingface-llm.yaml
```

---

## 📚 Reading List for Deep Dive

### Must-Read Files
```bash
# Architecture understanding
- docs/README.md
- pkg/apis/serving/v1beta1/inferenceservice_types.go
- pkg/apis/serving/v1beta1/predictor.go

# Controller logic
- pkg/controller/v1beta1/inferenceservice/controller.go
- pkg/controller/v1beta1/inferenceservice/reconcilers/

# Python SDK
- python/kserve/kserve/model.py
- python/kserve/kserve/model_server.py
- python/kserve/kserve/protocol/
```

### Recent PRs to Review (Learn from Others)
```bash
# View recent merged PRs
open "https://github.com/kserve/kserve/pulls?q=is%3Apr+is%3Amerged+sort%3Aupdated-desc"

# Focus on these labels:
# - good first issue (beginner friendly)
# - documentation (easier to understand)
# - bug (see debugging approaches)
```

---

## 🎯 Pre-Interview Practice Tasks

### Task 1: Deploy Your First Model (15 min)
```bash
# Follow Example 1 above
# Make sure you can successfully:
# - Create an InferenceService
# - Get prediction response
# - See autoscaling in action
```

### Task 2: Explore the API (15 min)
```bash
# Read the InferenceService type definition
code pkg/apis/serving/v1beta1/inferenceservice_types.go

# Answer these questions:
# - What fields are required?
# - What optional fields exist?
# - What protocols are supported?
# - What's the difference between predictor, transformer, explainer?
```

### Task 3: Trace a Request (20 min)
```bash
# Create an InferenceService
# Use kubectl logs to trace a request through:
# 1. Ingress gateway logs
# 2. Transformer logs (if using)
# 3. Predictor logs
# 4. Response

# This helps understand the data flow
```

### Task 4: Read One Controller (20 min)
```bash
# Open and read (don't need to fully understand):
code pkg/controller/v1beta1/inferenceservice/controller.go

# Focus on:
# - The Reconcile function
# - What resources it creates
# - How it handles errors
```

---

## 🐛 Common Issues & Solutions

### Issue: InferenceService stuck in "Not Ready"
```bash
# Debug steps:
kubectl describe isvc <name>
kubectl get events | grep <name>
kubectl logs -n kserve -l control-plane=kserve-controller-manager
```

### Issue: Can't access the model endpoint
```bash
# Check ingress:
kubectl get svc -n istio-system
kubectl get gateway -n kserve
kubectl get virtualservice

# Test from inside cluster:
kubectl run curl --image=curlimages/curl -it --rm -- /bin/sh
# Then inside: curl http://sklearn-iris-predictor-default.default.svc.cluster.local/v1/models/sklearn-iris
```

### Issue: Model server fails to start
```bash
# Check storage URI:
kubectl logs <pod-name> -c storage-initializer

# Check model server:
kubectl logs <pod-name> -c kserve-container
```

---

## ✅ Pre-Interview Checklist

**Technical Verification:**
- [ ] Successfully deployed an InferenceService
- [ ] Made a prediction request
- [ ] Observed autoscaling behavior
- [ ] Explored the codebase structure
- [ ] Read at least 2 key files in pkg/apis/
- [ ] Understand the basic reconciliation flow

**Knowledge Verification:**
- [ ] Can explain InferenceService components
- [ ] Know the difference between predictor/transformer/explainer
- [ ] Understand control plane vs data plane
- [ ] Know what ServingRuntime is
- [ ] Can name 3-4 supported frameworks
- [ ] Aware of current roadmap focus (GenAI/LLM)

**Interview Readiness:**
- [ ] Can deploy a model from memory
- [ ] Have 1-2 examples ready to discuss
- [ ] Prepared questions for interviewer
- [ ] Know what you want to contribute to
- [ ] Comfortable saying "I don't know but I'd learn"

---

## 🎤 Practice Explaining (Out Loud!)

Try explaining these to yourself or a friend:

1. "Let me show you how to deploy a model with KServe..."
2. "Here's what happens when you create an InferenceService..."
3. "The difference between predictor and transformer is..."
4. "KServe handles autoscaling by..."
5. "I'm interested in contributing to [X] because..."

---

## 🚀 Next Steps After Interview

If you get the position:
1. Join CNCF Slack channels
2. Attend community meeting
3. Pick a "good first issue"
4. Set up full development environment
5. Make your first PR!

---

**Good luck with your hands-on exploration! 🎉**

Remember: It's better to have tried one example and understood it deeply than to have read everything superficially.

