# Fine-Tuning Phi-3-Mini-4k-Instruct for Text-to-SQL using LoRA and Quantization

This project focuses on **fine-tuning Microsoft’s [Phi-3-Mini-4k-Instruct](https://huggingface.co/microsoft/phi-3-mini-4k-instruct)** model for **Text-to-SQL generation** using **LoRA (Low-Rank Adaptation)** and **quantization techniques**.  

The primary goal is to achieve **high performance** while maintaining **efficient memory usage**, allowing training and inference on **limited hardware**.

---

## 🚀 Project Overview

- **Base Model:** Microsoft Phi-3-Mini-4k-Instruct
- **Data Set:** b-mc2/sql-create-context
- **Task:** Text-to-SQL generation  
- **Techniques Used:**  
  - 🧠 **LoRA (Low-Rank Adaptation)** — lightweight fine-tuning  
  - ⚡ **4-bit Quantization (QLoRA)** — memory-efficient training  
  - 📊 **Prompt Engineering** — for better natural language to SQL mapping  
- **Frameworks:**  
  - Hugging Face Transformers  
  - PEFT (Parameter-Efficient Fine-Tuning)  
  - BitsAndBytes (for 4-bit quantization)  
  - PyTorch  

---

## 🚀 Project Structure

```
Finetune-Phi-3-mini-4k-instruct-with-Text-to-sql-v1-using-LoRA-and-Quanitzed-4-bit-model/
│
├── corpus/                       # Training and evaluation datasets
│   ├── train.json
│   └── test.json
│
├── notebooks/                    # Jupyter notebooks for experimentation
│   └── LoRA_finetuning.ipynb
│
├── models/                       # Saved model checkpoints & adapters
│   └── Phi-3-mini-4k-instruct_final_/
│
├── requirements.txt              # Project dependencies
├── .gitignore                    # Ignored files and folders
├── LICENSE                       # License information
├── README.md                     # Project documentation

```

## 🧠 Model Architecture

The fine-tuning pipeline builds on **Microsoft’s Phi-3-Mini-4k-Instruct**, adapted for **Text-to-SQL generation** through LoRA and quantization.

### 🔹 Overall Workflow

```text
┌──────────────────────────────┐
│  Natural Language Question   │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  Tokenizer (Phi-3 Tokenizer) │
└──────────────┬───────────────┘
               │
               ▼
┌────────────────────────────────────┐
│  Base Model: Phi-3-Mini-4k-Instruct │
│   - Transformer Decoder Blocks      │
│   - Pre-trained on instruction data │
└──────────────┬─────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│  LoRA Adapters (Low-Rank Updates)            │
│   - Injected into attention layers           │
│   - Trains only a few million parameters     │
│   - Keeps base model weights frozen          │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌────────────────────────────────────┐
│  Quantization Layer (4-bit QLoRA)  │
│   - Uses BitsAndBytes quantization │
│   - Reduces GPU memory usage 2–3×  │
└──────────────┬─────────────────────┘
               │
               ▼
┌──────────────────────────────┐
│   Decoder Output (SQL Query) │
└──────────────────────────────┘
```
## 🧩 Features

✅ Fine-tunes Phi-3-Mini-4k-Instruct for SQL query generation  
✅ Uses LoRA for parameter-efficient updates  
✅ Supports 4-bit quantized training (QLoRA)  
✅ Enables training on consumer GPUs (e.g., RTX 3060/4060)  
✅ Easily extendable to other instruction-based tasks  

---

## 🧠 Architecture

The fine-tuning pipeline builds on top of **Microsoft’s Phi-3-Mini-4k-Instruct**, adapting it for **Text-to-SQL** generation through LoRA and quantization.  

### 🔹 Overall Workflow


---

### 🔹 Key Components

| Component | Description |
|------------|-------------|
| **Phi-3-Mini-4k-Instruct** | A compact 3B parameter instruction-tuned model by Microsoft. Serves as the base model for fine-tuning. |
| **Tokenizer** | Converts natural language inputs into token IDs suitable for the Phi-3 architecture. |
| **LoRA Layers** | Lightweight low-rank matrices added to attention layers for efficient fine-tuning. Only these parameters are updated during training. |
| **Quantization (QLoRA)** | 4-bit quantization (using BitsAndBytes) dramatically reduces VRAM consumption, enabling training on consumer GPUs. |
| **Text-to-SQL Head** | The final model generates SQL queries conditioned on natural-language instructions. |

---

### 🔹 Advantages of This Architecture
- ⚙️ **Parameter-efficient:** LoRA tunes <1% of total parameters  
- 💾 **Memory-efficient:** QLoRA enables fine-tuning on GPUs with as little as 8GB VRAM  
- 🧠 **Instruction-aligned:** Builds on Phi-3’s strong instruction-following capabilities  
- 🗄️ **Domain-adaptable:** Easily retarget to other structured data generation tasks (e.g., Text-to-JSON, Text-to-Python)

---

Would you like me to **integrate this Architecture block** seamlessly into your full `README.md` (with formatting adjusted for GitHub display)?  
I can reflow the document so it’s professional, visually clear, and ready to commit.

