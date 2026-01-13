# Exploring ML Model Serving with KServe (KFServing): Practical Notes for Production

Source video:
- https://www.youtube.com/watch?v=FX6naJLaq2Y

## What this post is
A practical, ops-focused walkthrough of **KServe** (formerly **KFServing**) and why it’s useful for serving ML models on Kubernetes—covering the core CRDs, runtime components, production features (autoscaling, canary), and advanced patterns (inference graphs, ModelMesh).

---

## 1) What is KServe?

**KServe** is a Kubernetes-native model serving layer implemented as **Custom Resource Definitions (CRDs)**.  
The main value proposition: it hides a lot of the plumbing behind production serving (traffic management, scaling, and integrations) behind a **declarative API**.

### Why teams adopt it
- You define “serve this model” as YAML (not a bespoke deployment per framework).
- It integrates with an infrastructure stack (often Knative + Istio) so the serving surface is consistent across runtimes.
- It standardizes how clients call models, reducing client-side coupling to a specific serving runtime.

---

## 2) Core Building Block: `InferenceService`

A standard KServe deployment is an **`InferenceService`**, typically composed of:

### Predictor (required)
- Hosts the model + serving runtime (e.g., TorchServe, Triton, sklearn server, TF server).
- Exposes HTTP/gRPC endpoints.

### Transformer (optional)
- **Pre-processing**: raw input → model-ready format (tokenization, feature engineering, vectorization).
- **Post-processing**: model output → response schema (labels, thresholds, formatting).

**Hard truth:** Transformers are great for portability, but they are also another hop that can add latency and failure modes. Use them when you need consistent, versioned logic—not as a dumping ground for messy code.

### Explainer / Detector (optional)
- Explainability plugins (e.g., “why did the model predict this?”).
- Detection hooks for issues like drift/adversarial patterns.

**Reality check:** “Explainers” don’t automatically make a system trustworthy. They add interpretability artifacts; they don’t validate correctness.

---

## 3) Production Features That Actually Matter

### Autoscaling + scale-to-zero
- KServe can scale replicas based on request volume.
- With zero traffic, it can **scale down to zero** to save CPU/GPU cost.

**Tradeoff you must accept:** scale-to-zero introduces **cold starts**. If your SLO needs consistently low p95 latency, you may need min replicas > 0, warming, or different scaling settings.

### Canary rollouts (safe model promotion)
- Route a small % of traffic (e.g., **10%**) to a new version.
- Promote gradually if metrics look good.

**Non-negotiable:** canary is useless without the ability to **measure** (latency, error rate, business KPIs, drift signals) and revert quickly.

### Standardized inference protocol (V2)
- KServe supports a standardized “V2” inference protocol across runtimes.
- Benefit: clients don’t need to change when you swap runtimes/frameworks.

**Don’t oversell this:** protocol standardization helps client integration, but runtime differences can still affect model packaging, supported features, and performance.

---

## 4) Advanced Architectures

### Inference Graphs (compose models into workflows)
Use inference graphs to build:
- **Sequences** (Model A → Model B)
- **Splitters** (weighted traffic to multiple models)
- **Ensembles** (parallel models → combined result)

**Reality check:** inference graphs are for *serving-time composition*, not a replacement for offline pipelines, feature stores, or full orchestration systems.

### ModelMesh (multi-model serving at scale)
If you have **thousands of small models**, ModelMesh can:
- Pack multiple models into fewer pods
- Reduce Kubernetes overhead (pods/IPs)
- Improve density and utilization

**What people miss:** multi-model systems introduce cache/eviction behavior and “noisy neighbor” effects at the *model* level. You still need capacity planning and performance testing.

---

## 5) The Infrastructure Layer (what’s happening under the hood)

### Storage Initializer (init container)
- Downloads model artifacts from object storage (S3 / GCS / Azure) at pod startup.

**Operational implication:** startup time depends on artifact size + storage throughput. Large models + scale-to-zero can be painful if you don’t manage caching or warm replicas.

### Queue Proxy (Knative component)
- Provides buffering, concurrency control, and helps prevent overload during bursts.

### Monitoring + logging (including payload logging)
- Supports telemetry and asynchronous payload logging for later analysis.

**Hard rule:** treat payload logs as sensitive data. Redact, encrypt, and control access—especially if requests include PII.

![KServe Example](kserve.png)
---

## 6) Minimal Example: `InferenceService` YAML

> This is a simplified example to illustrate structure (predictor + optional canary annotation patterns).

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: iris-sklearn
  annotations:
    # Example: canary rollout traffic split (implementation details vary by setup)
    # serving.kserve.io/rollout-duration: "10m"
spec:
  predictor:
    sklearn:
      storageUri: "s3://my-bucket/models/iris/v1/"