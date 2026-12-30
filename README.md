<img src="research.svg" width="100%" alt="Abhinav Krishna Diddigam — ML systems, AI safety and interpretability. Animated model-execution diagram." />

<p align="center">
<a href="https://www.linkedin.com/in/abhinav-krishna-diddigam-0a99ab316/"><b>LinkedIn</b></a> &nbsp; / &nbsp;
<a href="https://leetcode.com/u/rUp1loi2gQ/"><b>LeetCode</b></a> &nbsp; / &nbsp;
<a href="https://codeforces.com/profile/abhididdigam9"><b>Codeforces</b></a> &nbsp; / &nbsp;
<a href="mailto:abhi6767cp@gmail.com"><b>Email</b></a>
</p>

# Abhinav Krishna Diddigam

**I work on how language models run—and when they should stop answering.**

Computer Science undergraduate at **BIT Mesra**, working across LLM inference, model evaluation, and applied AI. My current research explores **abstention**: helping models recognize ambiguous or unanswerable questions and respond appropriately. Alongside that, I’m co-building **ServeLLM**, an educational inference engine implemented from scratch.

I’m interested in **AI safety and mechanistic interpretability**, especially the connection between what a model computes internally, how confident it should be, and whether we can trust its behavior.

<p>
<a href="#inference-from-the-inside-out">Inference</a> ·
<a href="#research--experience">Research & experience</a> ·
<a href="#selected-projects">Projects</a> ·
<a href="#research-interests">Research interests</a> ·
<a href="#competitive-programming--recognition">Recognition</a>
</p>

---

## Inference, from the inside out

### ServeLLM
**From-scratch LLM inference engine · two-person project · private repository**

An educational, vLLM-inspired runtime targeting **Qwen2.5-0.5B-Instruct**. The project connects a PyTorch model runner to a C++20 runtime through pybind11, with Triton GPU kernels and an OpenAI-compatible FastAPI interface.

<table>
<tr><th align="left">Layer</th><th align="left">What the engine does</th></tr>
<tr><td>Model execution</td><td>Loads weights directly and implements the transformer forward pass: RMSNorm, RoPE, grouped-query attention, and SwiGLU.</td></tr>
<tr><td>Memory & scheduling</td><td>Paged KV-cache blocks, prefix caching, LRU eviction, and continuous batching.</td></tr>
<tr><td>GPU execution</td><td>Triton paged-attention decode with a PyTorch reference path.</td></tr>
<tr><td>Serving & validation</td><td>Streaming API, reference-equivalence tests, and throughput/latency benchmarks.</td></tr>
</table>

**My merged contributions**

- **Model execution and generation:** implemented configuration, checkpoint loading, tokenizer/stop-token handling, sampling, and autoregressive generation.
- **KV-cache baseline:** added preallocated per-layer caches, in-place K/V updates, and separate prefill/decode paths. Added tiny-model and Hugging Face greedy-equivalence tests, plus a benchmark against full-sequence recomputation.
- **Triton paged-attention decode:** implemented the GPU kernel and decode-only CUDA dispatch, with reference comparisons and a fallback for other workloads.

This is where I’m learning the details that sit underneath an inference API: cache layout, attention execution, correctness across implementations, and measuring the effect of an optimization.

## Research & experience

### Machine Learning Lab · BIT Mesra
**Undergraduate Research Intern · August 2026–present · under Dr. Lavania**

Working on an LLM recovery module using agentic abstention to calibrate certainty and stop generation when a prompt is ambiguous or fundamentally unanswerable. Evaluating decision-making and safe-refusal behavior with **AbstentionBench**, including **FreshQA** and **BBQ**, with Abstention F1 as an evaluation target.

### Digital Innovation Lab
**Research Assistant · VLM Evaluation & Explainable AI · May–June 2026**

Supported evaluation of CLIP and smaller vision-language models, adapting benchmarks for the INS MM Bench dataset. Applied explainability techniques and systematic prompting to inspect feature alignment, model reasoning, and multimodal outputs.

### Clientell AI
**Business Analytics Intern · July–November 2025 · remote**

Used SQL and Python to extract, clean, and qualify **500+ enterprise CRM leads**. Analyzed AI adoption in the Salesforce ecosystem and translated business data into insights and recommendations for go-to-market planning.

## Selected projects

<table>
<tr>
<td width="50%" valign="top">

### <a href="https://github.com/AbhiGit27/MLViz">MLViz ↗</a>
Interactive ML experiments with editable 2D datasets, hyperparameter controls, decision boundaries, and training visualizations.

**Inside:** custom NumPy gradient descent, linear regression, decision trees, KNN, and SVM; React/Plotly frontend with a FastAPI backend.

</td>
<td width="50%" valign="top">

### <a href="https://github.com/AbhiGit27/insightpilot">InsightPilot ↗</a>
An analytics agent that investigates CSV datasets and produces reports.

**Inside:** Gemini selects analytical actions; deterministic Pandas/NumPy tools execute them. Structured planning, investigation memory, validation, and fallback behavior keep the workflow inspectable.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### <a href="https://github.com/AbhiGit27/BITLEARN">BITlearn ↗</a>
A textbook-grounded study assistant for operating systems, computer architecture, and programming.

**Inside:** semantic retrieval with ChromaDB and SentenceTransformers, query expansion, page-level references, explanation levels, and multilingual answers.

</td>
<td width="50%" valign="top">

### <a href="https://github.com/AbhiGit27/PINN-sample-2DMotion">Physics-informed learning ↗</a>
A small physics-informed neural-network experiment for projectile trajectories with noisy observations.

**Also:** <a href="https://github.com/AbhiGit27/Cache-Simulator">LRU/FIFO Cache Simulator</a> and <a href="https://github.com/AbhiGit27/abhi-does-neetcode">algorithm practice in C++</a>.

</td>
</tr>
</table>

## Open-source contribution

**[Maia-3 · CSSLab](https://github.com/CSSLab/maia3/pull/27)** — proposed making model-loading diagnostics opt-in so Windows chess GUIs that merge stderr and stdout receive a clean UCI stream. The pull request includes a verbose flag, documentation, and tests for both startup modes.

## Research interests

The questions I want to explore next:

| Direction | Questions I’m interested in |
| :--- | :--- |
| **AI safety & abstention** | When should a model answer, ask for clarification, or abstain? How do we evaluate that decision beyond answer accuracy? |
| **Mechanistic interpretability** | Which internal features and computations influence uncertainty and refusal? Can interventions help distinguish a useful explanation from a plausible story? |
| **Evaluation & reliability** | How do model behavior and confidence change across prompts, tasks, and distribution shifts? |
| **Efficient inference** | How do memory management, batching, and kernel choices affect latency, throughput, and correctness? |

My implemented work is strongest in inference and evaluation; mechanistic interpretability is a research direction I’m actively interested in developing.

## Competitive programming & recognition

- **Global rank 48 — IOL 2026 AI Track:** worked on a Qwen-1.5B neuro-symbolic pipeline for linguistic rule induction.
- **3rd place — GDG Ranchi, Break The Pattern:** a multimodal diagnostic concept combining ultrasound embeddings and clinical features.
- **Codeforces Specialist · 1481** and **LeetCode Knight · 1854**, with **600+ problems solved**, as recorded in my December 2026 résumé.
- **LeetCode:** global ranks **680** in Weekly 497 and **1749** in Biweekly 182.
- **ICPC prelims:** rank **1729**; **IICPC CodeFest:** rank **3853**.

## Toolkit

| Area | Technologies |
| :--- | :--- |
| Models & inference | Python, C++, PyTorch, Triton, pybind11 |
| Applied AI & retrieval | Gemini API, ChromaDB, SentenceTransformers, RAG |
| Data & evaluation | SQL, Pandas, NumPy, Matplotlib, model benchmarking |
| Applications | FastAPI, Streamlit, React, JavaScript, TypeScript |
| Foundations | Data structures, algorithms, operating systems, databases, computer networks, NLP |

## Education

**Birla Institute of Technology, Mesra** — B.Tech., Computer Science · **2024–present**  
**CGPA: 8.85/10**, recorded in December 2026.

<details>
<summary>Earlier education</summary>

**FIITJEE Junior College, Hyderabad** · 2022–2024  
Grade XII: **96.5%** · JEE Main: **99 percentile**, AIR **15,815**.

</details>

---

### Let’s work on models we can understand and use reliably.

I’m interested in research and engineering opportunities involving **LLM infrastructure, AI safety, interpretability, and evaluation**. If your team is working on these problems, I’d like to talk.

**[Email](mailto:abhi6767cp@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/abhinav-krishna-diddigam-0a99ab316/)**


