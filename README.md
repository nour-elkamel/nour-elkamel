# Hi, I'm Nour EL KAMEL

**Senior AI Engineer** at Parfums Christian Dior (LVMH) | ex-AI Research Engineer at SLB AI Lab | Télécom Paris & IP Paris (École Polytechnique)

ML engineer with a research and mathematical background who ships to production. At Dior I build **self-improving agents** that learn from real usage, measured against a rigorous evaluation methodology before anything ships. At SLB I led research on **VLM distillation** and multi-agent LLM systems, published at EAGE 2024 and 2026.

## 📄 Publications

- **From Field Logs to Actionable Insights: A Multi-Agent LLM Approach for Factual Summarization of Drilling Data**
  *European Association of Geoscientists & Engineers, 87th EAGE Annual Conference & Exhibition, Jun 2026*
- **Towards structured information extraction using OCR-free transformer model for energy documents**
  *European Association of Geoscientists & Engineers, 85th EAGE Annual Conference & Exhibition, Jun 2024, Vol. 2024, p.1-5* ([paper](https://www.earthdoc.org/docserver/fulltext/2214-4609/2024/eage-annual-2024/1528.pdf))

## 🏛️ Senior AI Engineer, Parfums Christian Dior (LVMH) · Jan 2026 to present

### 🔁 Self-improving agents: Dior HR Agent (with Prof. James Zou's lab, Stanford)
- Built and implemented self-improving agents for the Dior HR agent, grounded in recent research: **GEPA** and **TextGrad** (prompt optimization), **CollabLLM** (RLHF-style post-training of multi-turn behavior) and context engineering (**Dynamic Cheatsheet**, **Agentic Context Engineering**), all implemented.
- Built an **RLHF-style feedback loop**, partially shipped, that mines **implicit feedback from live production usage** to drive the agent's improvement.

### 🚀 Agents in production
- Led the migration from a RAG pipeline to an **agentic architecture with skills and tools**: v2 design with fast/deliberation paths and a Reflexion Gate, targeting the failure modes the evaluation exposed.
- Designed the evaluation methodology end to end: a **failure taxonomy over live traffic** (partial answers 45%, factually incorrect 23%) to localize errors in model, retrieval or data; an **80-case ground-truth benchmark** covering 8 weakness types annotated with the HR business owners; and **LLM-as-a-judge** (Gemini 2.5 Pro) over ~13.5K production outputs with cost modelling. Every change is measured against these failure modes before it ships.
- Hardened the agent against **role-hijacking** beyond native Vertex AI guardrails: system-prompt defenses, regex and semantic intent classifiers, output validation and multi-turn monitoring.
- Scaled **EBC Copilot**, an agentic assistant for beauty consultants, from the US to Europe.
- Built a **VLM-based document ingestion pipeline** (Gemini) for ~13K mostly scanned documents across three industrial sites, with a two-level taxonomy, MinHash+LSH deduplication and full token/cost modelling.

## 🔬 AI Research Engineer, SLB AI Lab · Nov 2023 to Jan 2026

- **VLM distillation for edge deployment** (research project, designed and supervised): compared **black-box** (teacher outputs), **white-box** (teacher internal signals) and **self-distillation** with **Gemma-3-4b** as student. Controlled ablations across the three paradigms, trained with Unsloth + TRL + DeepSpeed, reaching **+50% accuracy** on marker and depth extraction from geological reports under tight latency and compute budgets.
- **Multi-agent LLM system for drilling intelligence:** multimodal agentic pipeline extracting and classifying drilling highlights and lowlights, with automated fact-checking modules to minimize hallucinations and an evaluation protocol for factual consistency. **Published at EAGE 2026.**
- **RAG for patent analysis:** domain-based classification, context compression and reranking, measured with a custom evaluation harness (NDCG, Recall@k, faithfulness), accelerating prior-art search.
- **Document AI:** fine-tuned Donut (OCR-free transformer) on energy documents (91% accuracy, 82% F1) with a synthetic table generator, plus VQA (82% F1); benchmarked LLaMA-2 + LoRA against zero-shot Qwen-VL. **Published at EAGE 2024.**

## 🧪 Personal Projects

| Project | Description |
|---------|-------------|
| [llm-alignment-from-scratch](https://github.com/nour-elkamel/llm-alignment-from-scratch) | DPO & GRPO implemented from scratch in pure PyTorch with ablation studies |
| [vlm-distillation-benchmark](https://github.com/nour-elkamel/vlm-distillation-benchmark) | Systematic comparison of black-box, white-box & self-distillation for VLMs |
| [moe-from-scratch](https://github.com/nour-elkamel/moe-from-scratch) | Small Mixture-of-Experts transformer built from scratch with routing analysis |
| [huggingface/transformers #25472](https://github.com/huggingface/transformers/pull/25472) | Merged fix to `DonutProcessor.token2json` |

## Tech Stack

```
Agents:      GEPA, TextGrad, CollabLLM, context engineering, RAG & agentic frameworks, LLM-as-a-judge
Training:    PyTorch, Transformers, PEFT, TRL, Unsloth, DeepSpeed, Accelerate
Models:      Gemini, GPT-4o/4.1, Mistral, LLaMA, Gemma
Evaluation:  lm-evaluation-harness, W&B, TensorBoard
Infra:       GCP (Vertex AI, BigQuery), Kubernetes, Docker, Azure CI/CD
```

## Get in Touch

- [Website](https://nour-elkamel.github.io)
- [LinkedIn](https://www.linkedin.com/in/nour-el-kamel/)
- [Email](mailto:nourelkamelpro@gmail.com)
- [Hugging Face](https://huggingface.co/nour-elkamel)
