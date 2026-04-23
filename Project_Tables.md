### Table 1: Performance Evaluation (Transformer vs. LLM)

| Evaluation Metric | Transformer (mT5-Small) | Generative LLM (Gemma-2B) |
| :--- | :--- | :--- |
| **ROUGE-1 (Vocabulary Match)** | 14.2% | 38.5% |
| **ROUGE-L (Sentence Structure)** | 11.8% | 31.2% |
| **BLEU Score (Exact Match)** | 4.1% | 18.6% |
| **Qualitative Output Assessment** | Often output random words or crashed. | Meaningful sentences, occasionally hallucinates. |

---

### Table 2: Model Architecture and Parameter Comparison

| Feature | Transformer (mT5) | Generative LLM (Gemma-2B-Instruct) |
| :--- | :--- | :--- |
| **Architecture Type** | Encoder-Decoder (Seq2Seq) | Decoder-Only (Causal LM) |
| **Total Parameters** | ~300 Million | ~2.5 Billion |
| **Training Method** | Full Fine-Tuning | QLoRA (Low-Rank Adaptation) |
| **Hardware Requirement** | CPU / Basic GPU | Cloud T4 GPU (for training) |
| **Storage Size (Weights)** | ~1.2 GB | ~1.8 GB (Quantized to 4-bit GGUF) |
| **Context Window** | 512 Tokens | 8192 Tokens |

---

### Table 3: Technology Stack and Tools Used

| Tool / Framework | Purpose in Project |
| :--- | :--- |
| **Hugging Face (`transformers`)** | Core library used for downloading base models and tokenizers. |
| **Hugging Face Datasets** | Used to load the `aitamilnadu/thirukkural_instruct` dataset. |
| **Unsloth** | Used for 2x faster, memory-efficient fine-tuning of the Gemma model. |
| **PyTorch (`torch`)** | The foundational deep learning backend used for tensor operations. |
| **BitsAndBytes** | Enabled 4-bit quantization to prevent GPU out-of-memory errors. |
| **Llama.cpp (`llama-cpp-python`)**| Used to run the exported GGUF model offline on a local CPU. |
| **Streamlit** | Framework used to build the local web-based user interface (UI). |
| **Google Colab** | Cloud environment providing a free NVIDIA T4 GPU for training. |
