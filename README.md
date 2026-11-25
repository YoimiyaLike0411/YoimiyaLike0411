<div align="center">

# Hi, I'm YoimiyaLike0411 👋

**AI Researcher & Developer — Multimodal Causal Reasoning · Vision-Language Models · Embodied AI & RL**

[![GitHub](https://img.shields.io/badge/GitHub-YoimiyaLike0411-181717?style=flat-square&logo=github)](https://github.com/YoimiyaLike0411)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/)

</div>

---

### Research & Engineering Interests

- **Visual Causal Reasoning & Multimodal LLMs**: Bridging structured causal planning (VLM) with multi-step visual generation and counterfactual forecasting.
- **Embodied AI & Reinforcement Learning**: Dexterous grasping, locomotion/manipulation control, and policy learning.
- **Efficient Fine-Tuning & Evaluation**: QLoRA adaptation on consumer GPUs, dual-track human + VLM evaluation pipelines.

---

### Featured Project

#### [Visual Causal Chain Generation (`visual-causal-chain`)](https://github.com/YoimiyaLike0411/visual-causal-chain)
> **Predicting Multi-Step Visual Futures from a Single Image and a Natural-Language Intervention**

<a href="https://github.com/YoimiyaLike0411/visual-causal-chain">
  <img src="https://raw.githubusercontent.com/YoimiyaLike0411/visual-causal-chain/main/assets/example_001_domino.jpg" alt="Visual Causal Chain Example" width="100%" />
</a>

- **Decoupled Two-Stage Pipeline**: Stage 1 VLM Planner (`qwen-vl-plus` / `Qwen2-VL-7B QLoRA`) outputs a structured JSON causal chain; Stage 2 Chained Image Editor (`wanx2.1-imageedit` / `FLUX.1-Kontext`) renders frame-by-frame visual futures with periodic re-anchoring (`k = 2`) to prevent scene drift.
- **SSv2-Causal Dataset**: Curated **9,297** VLM-annotated causal chains from Something-Something V2 (220K videos → 22 causal categories) for single-RTX-3090 QLoRA fine-tuning.
- **Key Results**: **+98.5%** Human Overall score gain (`4.03` vs `2.03`), **+136.6%** Causal Coherence gain, and **96.6%** pairwise win rate over unplanned baselines (human–VLM Pearson $r = 0.728$).

---

### Selected Repositories

| Repository | Focus | Description |
| :--- | :--- | :--- |
| [**`visual-causal-chain`**](https://github.com/YoimiyaLike0411/visual-causal-chain) | Multimodal · Causal AI | End-to-end two-stage framework for multi-step visual causal chain prediction from a single image |
| [**`rlx_dex_grasp_ext`**](https://github.com/YoimiyaLike0411/rlx_dex_grasp_ext) | Embodied AI · RL | Dexterous grasping reinforcement learning extension |
| [**`rlx_lmc`**](https://github.com/YoimiyaLike0411/rlx_lmc) | Reinforcement Learning | RL control & locomotion/manipulation experiments |

---

### Tech Stack

- **Frameworks & ML**: `PyTorch` · `Transformers` · `Diffusers` · `PEFT / QLoRA` · `Qwen2-VL` · `FLUX.1-Kontext`
- **Languages & Tools**: `Python` · `Git` · `Linux` · `CUDA` · `Docker`
