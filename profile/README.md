Thalamus
========

<a href="https://github.com/thalamus-ai"><img align="left" width="150" height="170" src="https://raw.githubusercontent.com/neonephos/artwork/refs/heads/main/projects/thalamus/primary/color/thalamus-primary-color.svg"></a>

**Thalamus** provides sovereign LLM inference on any Kubernetes cluster and removes vendor and provider lock-in situations.

Thalamus covers the inference layer from GPU node to OpenAI-compatible API.
It exposes one API for model management and one API for inference consumption.
Both APIs stay consistent across serving backends, infrastructure providers and GPU vendors.

Operators declare models as Kubernetes resources. Thalamus reconciles them onto the serving backend.
The sovereign stack builds on the industry-standards llm-d and vLLM. 

Operators run open-weight models on their own hardware or at a partner location and keep full control over models, weights and data.
