<div align="center">


<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1d4ed8,100:14b8a6&height=190&section=header&text=Tan%20Yongjie&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38" alt="Tan Yongjie profile banner" />

# 谭永杰 · Tan Yongjie

### Control Engineering Master's Student · Agent Engineer · Industrial AI Researcher

**Defect Inspection Foundation Models · Reliable Agents · Context and Memory Systems**

[![GitHub](https://img.shields.io/badge/GitHub-winkeytan123--source-181717?style=for-the-badge&logo=github)](https://github.com/winkeytan123-source)
[![Research](https://img.shields.io/badge/Research-Defect%20Inspection%20Models-2563eb?style=for-the-badge)](https://github.com/winkeytan123-source)
[![Location](https://img.shields.io/badge/Location-Guangzhou%2C%20China-0f766e?style=for-the-badge)](https://github.com/winkeytan123-source)

</div>

<div align="center">


> I build systems that make AI agents more reliable, inspectable and useful in real engineering workflows.

</div>

## About me

I am a master's student in **Control Engineering** at **Guangdong University of Technology**. My undergraduate background is in **Data Science and Big Data Technology**.

My current research focuses on **defect inspection foundation models**, with an interest in connecting multimodal intelligence, industrial inspection and dependable agent systems. I also enjoy building practical infrastructure for agents, including memory, context management, checkpoint and resume, tool governance and evaluation.

- 🎓 M.Eng. student in Control Engineering at Guangdong University of Technology
- 📚 B.Sc. in Data Science and Big Data Technology
- 🔬 Researching defect inspection foundation models and industrial AI
- 🧠 Interested in agent memory, context engineering, RAG and evaluation
- 🛠️ Former Agent Development Intern at Midea Group
- 🌱 Currently improving multimodal learning, PyTorch and reliable agent architectures

## Research interests

<div align="center">


| Area              | Topics                                                       |
| ----------------- | ------------------------------------------------------------ |
| Industrial AI     | Defect inspection foundation models, visual quality inspection, multimodal learning |
| Agent systems     | Agent memory, context management, checkpoint/resume, tool calling, run trace |
| Knowledge systems | RAG, hybrid retrieval, provenance, durable truth, preference governance |
| Evaluation        | Agent benchmarks, regression harnesses, long-context evaluation, failure analysis |

</div>

## Research output

### Identification of pain-related long non-coding RNAs for pulpitis prediction

[![Journal article](https://img.shields.io/badge/Clinical%20Oral%20Investigations-2025-2563eb?style=flat-square)](https://link.springer.com/article/10.1007/s00784-025-06164-0)
[![DOI](https://img.shields.io/badge/DOI-10.1007%2Fs00784--025--06164--0-0f766e?style=flat-square)](https://doi.org/10.1007/s00784-025-06164-0)

**Clinical Oral Investigations**, Volume 29, Article 75 · Published January 2025

**Role** · Co-first author with Ying He. The author contribution statement credits Yongjie Tan with computational analysis and participation in the original draft.

This study used bioinformatics analysis of RNA-sequencing data from normal and pulpitis samples to identify pain-related long non-coding RNAs and construct a prediction signature for pulpitis.

During undergraduate studies, participated in this bioinformatics research, focusing on the screening of lncRNAs associated with pulpitis pain, the construction of predictive models, and the analysis of potential regulatory mechanisms.

- Identified **1,830 differential RNAs** and seven co-expressed modules using differential analysis and WGCNA.
- Used hypergeometric testing and functional enrichment analysis to identify the pain-related module and its immune-response and differentiation pathways.
- Built an lncRNA-based classification model with LASSO, and used consensus clustering and GSVA to characterize pulpitis progression subtypes.
- Found that **LINC00426** and **MIR181A2HG** achieved a reported ROC-AUC of **1.0** in the classification model.
- Constructed an miRNA-mRNA-lncRNA regulatory network and identified **GATA3** and the **NF-kappa B signaling pathway** as candidate regulatory mechanisms.

**Methods** · RNA-seq · Differential expression analysis · WGCNA · LASSO · Consensus clustering · GSVA · lncRNA-miRNA-mRNA network · Bioinformatics

**Paper** · [Read the article on Springer Nature](https://link.springer.com/article/10.1007/s00784-025-06164-0)

## Education

| Degree                                            | Institution                                               | Period            |
| ------------------------------------------------- | --------------------------------------------------------- | ----------------- |
| **M.Eng. in Control Engineering**                 | Guangdong University of Technology · School of Automation | 2025.09 – 2028.06 |
| **B.Sc. in Data Science and Big Data Technology** | Guangdong University of Technology · School of Automation | 2021.09 – 2025.06 |

## Experience

### Midea Group · Agent Development Intern

**2026.07 – 2026.11**

#### MeiMem · person-first, provenance-aware, durable Memory OS

Built a long-term memory service for cross-repository conversations and client tasks inside an internal IDE. The system focused on provenance, recoverable writes, recall admission and cross-repository preference governance.

- Unified three event types into **Source**, **Evidence Fact** and **Task Episode**, with person and repository scopes, content-addressed IDs and provenance constraints.
- Exposed seven MCP tools for memory ingestion, recall and history queries.
- Designed a three-layer persistence model with Markdown durable truth, a SQLite control plane and LanceDB retrieval projections.
- Implemented write intent, cursor-last commit and outbox/replay flows to recover from interrupted writes and storage crash windows.
- Built hybrid retrieval with lexical/vector candidates, RRF, optional reranking and context admission under token budgets.
- Added lifecycle-aware preference governance so repository truth and global preferences remain separate and auditable.
- Created offline regression, long-context recall and prefilled-context coding A/B evaluation paths. Internal LoCoMo evaluation covered 200 diagnostic questions and 1,540 full questions, reaching **84.2% accuracy**. A repair-task comparison improved the pass rate by **27%**.

## Selected projects

### Tera · Local Code Agent Harness

[![Repository](https://img.shields.io/badge/Repository-Tera-181717?style=flat-square&logo=github)](https://github.com/winkeytan123-source/Tera)

**2026.01 – 2026.04** · `Python` · `Agent Harness` · `Tool Calling` · `Context Management` · `Checkpoint/Resume` · `Memory` · `Run Trace`

Tera is a local code-agent harness for model integration, tool execution, context management, task recovery, structured memory, run auditing and evaluation.

<details>
<summary><b>What I built</b></summary>


- Designed the agent harness architecture and unified model adapters, tool execution, conversation state and checkpoint recovery into a replayable execution path.
- Supported seven tool classes and three execution workflows.
- Added layered context management and budget-aware compression across 12 context groups. Average prompt length decreased from **7,082** to **5,664** tokens, with **16.19%** average compression and **33.28%** maximum compression.
- Built structured memory for task summaries, file summaries, process notes and related facts. Across 12 memory-dependent tasks, repeated file reads in follow-up stages decreased from **60 to 0**.
- Implemented checkpoint and resume across context overflow, interrupted execution and workspace migration. Workspace drift recognition reached **100%** across 10 recovery scenarios.
- Added tool safety and execution governance with parameter validation, workspace isolation, high-risk approval and duplicate-call interception.
- Built a layered evaluation loop covering runtime stability, modular gains and recovery boundaries, with fixed benchmarks and regression paths.
- On fixed regression tasks, maintained **100% pass rate**, **100% budget completion** and **100% verifier pass rate**.

</details>

### DataSearch · Intelligent Data Query Assistant

[![Repository](https://img.shields.io/badge/Repository-DataSearch-181717?style=flat-square&logo=github)](https://github.com/winkeytan123-source/DataSearch)

**2025.12 – 2026.02** · `Python` · `LangGraph` · `FastAPI` · `Qdrant` · `Elasticsearch` · `MySQL` · `Vue 3` · `SSE` · `Docker`

DataSearch is an enterprise-oriented natural-language data query assistant. It turns user questions into safe, explainable SQL queries across structured business data.

<details>
<summary><b>What I built</b></summary>


- Designed a LangGraph state-driven NL2SQL workflow with a **12-node DAG** covering intent parsing, schema selection, SQL generation, validation and execution.
- Built hybrid schema retrieval with Qdrant vector search and Elasticsearch full-text search to reduce field mismatch and enum hallucination.
- Added LLM reranking and SQL self-correction with AST checks and five safety rules. The self-correction loop improved single-pass SQL performance by **30.84%**.
- The retrieval and reranking path reached **100% accuracy** on the reported evaluation set, with **96.07% average recall**.
- Added a data flywheel that classifies **22 failure types**, collects failure cases and feeds verified corrections back into evaluation.
- Delivered an end-to-end service with FastAPI, asynchronous Uvicorn, Vue 3, Server-Sent Events and Docker.

</details>

## Technical skills

### Languages and frameworks

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)

### Agent and model systems

- Agent Skills, Harness Engineering, ReAct, Reflexion and Personal Agent architectures
- AutoGen, LangGraph, MCP, A2A and FastMCP
- Tool calling, context management, checkpoint/resume, memory lifecycle and run trace
- Transformer-based deep learning workflows with PyTorch
- RAG pipelines, hybrid retrieval, reranking and provenance-aware recall

### Data and infrastructure

- Qdrant, Milvus, LanceDB, Elasticsearch, MySQL and SQLite
- Linux development, Git, Docker, FastAPI and Uvicorn
- Async services, SSE, workspace isolation and evaluation harnesses

## Engineering principles

- **Make execution replayable**. Important agent decisions should leave an inspectable trace.
- **Treat context as a budget**. Retrieval and compression should protect the task objective.
- **Separate truth from preference**. Repository facts, user preferences and generated summaries need different lifecycles.
- **Design for recovery**. Checkpoints, idempotent writes and workspace drift detection belong in the core architecture.
- **Evaluate the whole system**. Model quality, system quality and runtime behavior should be measured separately.

## GitHub statistics

<div align="center">


<img height="165" src="https://github-readme-stats.vercel.app/api?username=winkeytan123-source&show_icons=true&hide_border=true&theme=tokyonight&rank_icon=github" alt="Tan Yongjie's GitHub statistics" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=winkeytan123-source&layout=compact&hide_border=true&theme=tokyonight" alt="Tan Yongjie's top languages" />

[![Tan Yongjie's activity graph](https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=winkeytan123-source&theme=tokyo-night&hide_border=true)](https://github.com/winkeytan123-source)

</div>

## Featured repositories

- [Tera](https://github.com/winkeytan123-source/Tera) · Local code-agent harness with context management, memory and recovery
- [DataSearch](https://github.com/winkeytan123-source/DataSearch) · Enterprise NL2SQL and intelligent data query assistant

## Contact

- GitHub · [@winkeytan123-source](https://github.com/winkeytan123-source)
- Email · 3106269684@qq.com
- Research and collaboration · Please open an issue or discussion in the relevant repository

<div align="center">


### Thanks for visiting my profile 👋

</div>
