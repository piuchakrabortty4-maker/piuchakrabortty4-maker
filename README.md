# Hi, I'm Piu 👋

I'm an automation engineer in Bengaluru, currently working in Windows/Wintel operations automation (PowerShell) at a global bank, and pursuing an MTech in AI/ML at BITS Pilani WILP alongside my job — Natural Language Processing, Architecting AI Systems, Deep Reinforcement Learning, and Artificial & Computational Intelligence.

My path here wasn't a straight line, and that's the point of this profile: I'm deliberately bridging **operations automation** — the world I know deeply — into **applied AI engineering**. The projects below are how I'm building that bridge in public.

## 🔧 Featured projects

### [AI-Assisted Windows Operations Agent](https://github.com/piuchakrabortty4-maker/ai-windows-ops-issue)
Turns a Windows server health snapshot into a prioritised incident summary: what is wrong, how bad it is, and what to do first.
- **PowerShell** health collector (CPU, memory, disks, services, event errors, uptime) emitting JSON
- **Deterministic rule-based severity scoring** — the default path needs no AI at all, so it's fast, free, and testable
- Optional **LLM on-call brief** layer (any OpenAI-compatible API), instructed never to invent facts beyond the report
- *Demonstrates: automation architecture, applied LLM tooling with guardrails, designing AI as an enhancement rather than a dependency*

### [Model Operations Monitor](https://github.com/piuchakrabortty4-maker/model-ops-monitor)
Watches a deployed model the way an operations engineer watches a server: is the data drifting, is quality degrading, when should a human look?
- **Drift detection** implemented from scratch: PSI, KL divergence, KS statistic — baseline vs current window
- **Data quality checks**: missing values, schema drift, out-of-range values
- **Performance decay tracking** as labels arrive, configurable alert thresholds, Markdown + JSON reports
- *Demonstrates: model operations / MLOps, statistics implemented manually rather than imported, monitoring design*

### [Document Q&A Assistant](https://github.com/piuchakrabortty4-maker/doc-qa-assistant)
A retrieval-based question-answering assistant over your own documents, with citations for every answer.
- **TF-IDF retrieval implemented manually** (tokenizer, IDF, cosine similarity) — understanding the baseline before reaching for embeddings
- Chunking with overlap, **source citations** on every answer, optional LLM composition layer (off by default)
- **Evaluation harness** with recall@k and MRR over sample questions — measuring retrieval quality instead of eyeballing it
- *Demonstrates: NLP, RAG pipeline design, evaluation methodology*

## 🧭 Where I'm headed

I'm mapping my experience toward three role families, and each project above is evidence for one or more of them:

| Role family | What I bring | Evidence here |
|---|---|---|
| **Forward-deployed AI** | Years of working inside enterprise operations; building AI tools that fit real workflows and constraints | Windows Ops Agent, Doc Q&A Assistant |
| **Model operations** | Monitoring mindset from infrastructure operations, applied to models in production | Model Ops Monitor |
| **Automation architecture** | Deep PowerShell/Wintel automation, now with AI layers designed responsibly | Windows Ops Agent |

## 🛠️ Skills

- **Automation & operations:** PowerShell, Windows Server/Wintel administration, incident workflows, health monitoring
- **Programming:** Python, PowerShell
- **AI/ML (studying + building):** NLP, retrieval/RAG, drift detection, LLM application design, reinforcement learning fundamentals
- **Engineering practice:** deterministic-first design, testing, CI, documentation

## 🌱 Honest note

These are **personal learning and portfolio projects**, built with sample data to practise combining operations automation with AI. They have not run in production, and I don't present them as past job experience. What they do show is how I think: understand the fundamentals by implementing them, design for reliability first, and add AI where it genuinely helps — with guardrails.

I'm always happy to talk about operations automation, applied AI, or learning in public. Reach me here on GitHub.
