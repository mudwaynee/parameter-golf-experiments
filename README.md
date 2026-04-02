# OpenAI Parameter Golf - 16MB Model Optimization

This repository is dedicated to my experiments for the **OpenAI Parameter Golf** competition. The goal is to build and optimize a language model that fits within the strict **16MB** size limit while maintaining high performance.

## 🛠 Planned Technical Approach
To achieve the best results under the 16MB constraint, I am focusing on the following techniques:
* **Architecture:** Designing a sub-10M parameter Transformer-based model.
* **Quantization:** Implementing 4-bit and 2-bit quantization (using GPTQ/GGUF) to minimize the model footprint.
* **Knowledge Distillation:** Distilling knowledge from larger state-of-the-art models like **Llama-3** and **Phi-3** into a compact student model.
* **Fine-tuning:** Using **LoRA** (Low-Rank Adaptation) to efficiently adapt the model to the target dataset.

## 🚀 Infrastructure
* **Compute:** Training and testing will be performed on **Runpod** using high-end GPUs (A100/H100).
* **Environment:** Python, PyTorch, and Hugging Face Transformers.

---
*Developed by @mudwaynee*
