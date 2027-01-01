<div align="center">
  <h1>Baichuan Sun, Ph.D.</h1>
  <p><b>Forward Deployed Engineer, Generative AI @ Google Cloud</b></p>
  <p><i>Hands-on AI engineering — from frontier model systems and distributed compute to working enterprise software.</i></p>
  <p align="center">
    <img src="https://img.shields.io/badge/Focus-Applied%20AI%20%26%20RL%20Post--Training-4285F4?style=flat-square&logo=google-cloud&logoColor=white" alt="Focus: Applied AI and RL post-training" />
    <img src="https://img.shields.io/badge/Compute-GKE%20%7C%20NVIDIA%20H200%2FB200-34A853?style=flat-square" alt="Compute: GKE and NVIDIA H200/B200" />
    <img src="https://img.shields.io/badge/Stack-NeMo--RL%20%7C%20Ray%20%7C%20PyTorch%20FSDP2-F58025?style=flat-square" alt="Stack: NeMo-RL, Ray, PyTorch FSDP2" />
  </p>
</div>

---

### What I Build

I am a statistical physicist turned software and ML systems engineer based in Melbourne, Australia. I work directly with customer engineering teams to take ambiguous, high-stakes AI problems — distributed post-training, agentic workflows, multimodal interfaces, optimization, and regulated deployments — from architecture to tested, operable software, then turn what holds up into reusable reference architectures and upstream fixes.

- **Build:** Own the technically uncertain path from hypothesis and architecture to working, tested code.
- **Scale:** Connect model choices to accelerator memory hierarchies, distributed collectives, security, sovereignty, and unit economics.
- **Multiply:** Convert single-engagement lessons into repeatable patterns, upstream fixes, and public technical writing.

---

### Selected Work

- **Distributed RL Post-Training (GKE · NVIDIA H200/B200):** Built end-to-end multi-node GRPO pipelines aligning Gemma 3 with NeMo-RL, Ray on GKE (Custom ComputeClasses, Dynamic Workload Scheduler, 8-NIC GPUDirect-RDMA), PyTorch FSDP2, and vLLM V1. Resolved a FlashInfer compatibility crash, filed an upstream FSDP2 safetensors checkpoint bug report ([NVIDIA-NeMo/RL #2029](https://github.com/NVIDIA-NeMo/RL/issues/2029)), built deterministic HF-verified checkpoint merging (lifting zero-shot MATH-500 Pass@1 on Gemma 3 1B from 40.2% to 46.4%, **+6.2 pp**), and published public recipes in [`b200-nemo-rl`](https://github.com/sunbc0120/b200-nemo-rl).
- **Accelerated Compute Migration:** Led the hands-on recovery of a large-scale computer-vision workload migration by refactoring coupled Conda, CUDA, and Ray dependencies and moving training onto elastic GKE/Ray clusters with Dynamic Workload Scheduler (DWS) and NVIDIA H200 GPUs.
- **Forecasting & Mathematical Optimization (Retail):** Developed a full-stack decisioning and agentic platform combining foundation-model time-series forecasting (BigQuery/TimesFM), causal uplift modeling (DoubleML), OR-Tools CP-SAT constrained optimization, overnight batch pre-staging, and automated test/evaluation harnesses.
- **Regulated Financial Services & MCP:** Engineered data-sovereign multi-agent verification workflows (Vertex AI Agent Engine, ADK) and a remote FastMCP parallel multimodal OCR microservice on Cloud Run under strict Australian data-residency, auditability, and fail-closed IAM controls.
- **Enterprise AI Assistant & Security Controls:** Pair-coded inside a customer engineering environment to ship a blended-search AI assistant with guardrails and Infrastructure-as-Code CMEK controls, escalating field-discovered platform gaps that led to upstream Google Cloud documentation updates and a Terraform provider fix.
- **Real-Time Multimodal & Voice Agents:** Built a reusable Python/FastAPI async WebSocket authentication and revocation proxy (OAuth 2.0, JWT, Firestore, Terraform; retired once native ephemeral tokens launched), alongside low-latency generative UI and bidirectional audio streaming agent patterns.

<sub>Customer identities and confidential commercial details are intentionally omitted.</sub>

---

### How I Operate

- **Without a playbook:** Research taught me to frame hypotheses, isolate variables, and converge on working systems under real constraints when no off-the-shelf pattern exists.
- **Under pressure:** Consulting taught me to stay clear when requirements conflict — turn ambiguity into concrete decisions and stay accountable through delivery rather than stopping at the deck.
- **Close to the metal:** I prefer writing the code, debugging the checkpoint or network boundary, and handing over something engineers can actually operate.

---

### Technical Range

| **Model & Agent Systems** | **Infrastructure & Distributed Systems** | **Engineering & Governance** |
| :--- | :--- | :--- |
| Gemini / Gemma 3 | GKE / Kubernetes / Ray | Python / FastAPI / Terraform (IaC) |
| GRPO / RL Post-Training (NeMo-RL, VERL) | NVIDIA H200 / B200 · RDMA | Automated evals & hermetic testing |
| PyTorch FSDP2 / DCP / vLLM | Cloud Run / Vertex AI / BigQuery | CMEK, IAM & data residency |
| TimesFM · DoubleML · OR-Tools CP-SAT | Dynamic Workload Scheduler (DWS) | AI unit economics & TCO |
| Multimodal Agents / ADK / FastMCP / Gemini Live API | Cloud Build CI/CD · WebSockets | Security proxies & auditability |

---

### Public Writing, Media & Open Source

- **Google Cloud (2026):**
  - Co-authored the pinned practitioner guide [*Scale Gemma 3 RL on GKE with NeMo-RL, Custom ComputeClasses, and 8-NIC RDMA*](https://discuss.google.dev/t/scale-gemma-3-rl-on-gke-with-nemo-rl-custom-computeclasses-and-8-nic-rdma/412994) on Google Developer Forums (featured in Google Cloud Blog's November 2026 [AI infrastructure](https://cloud.google.com/blog/topics/ai-infrastructure/whats-new-in-ai-infrastructure-this-month) and [What's new with Google Cloud](https://cloud.google.com/blog/topics/inside-google-cloud/whats-new-google-cloud) roundups).
  - Public recipes: [`sunbc0120/b200-nemo-rl`](https://github.com/sunbc0120/b200-nemo-rl) · Upstream issue: [NVIDIA-NeMo/RL #2029](https://github.com/NVIDIA-NeMo/RL/issues/2029) · Work referenced in NVIDIA GTC 2026 session [`gtc26-s82359`](https://www.nvidia.com/en-us/on-demand/session/gtc26-s82359/).
- **Amazon DenseClus:** Co-author and [PyPI maintainer](https://pypi.org/project/amazon-denseclus/) of [Amazon DenseClus](https://github.com/awslabs/amazon-denseclus), an AWS Labs package for mixed categorical/numerical clustering via UMAP + HDBSCAN ([138K+ cumulative downloads](https://pepy.tech/projects/amazon-denseclus)).
- **AWS Technical Writing & Media:** Authored and co-authored articles on the [AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/author/baichsun/), [AWS Open Source Blog](https://aws.amazon.com/blogs/opensource/author/baichsun/), and [AWS Prescriptive Guidance: ML Production-Ready Pipelines](https://docs.aws.amazon.com/pdfs/prescriptive-guidance/latest/ml-production-ready-pipelines/ml-production-ready-pipelines.pdf); recorded the [Amazon Titan Image Generator demo](https://aws.amazon.com/video/watch/5e67a1e3606/) and an AI-chatbot cloud-efficiency showcase (AWS marketing reported ~3M cross-channel impressions in the first three days).
- **Advisory:** Appointed independent moderation panel member for New Zealand MBIE's Transition Research Fund 2027 (*Technology for Prosperity* — Talent Development).

<div align="center">
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white" alt="Google Cloud" />
  <img src="https://img.shields.io/badge/NVIDIA_NeMo-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="NVIDIA NeMo" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/AWS_Labs-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS Labs" />
</div>

---

### Career Path

- **Google Cloud** *(Jan 2025 – Present):* Forward Deployed Engineer, Generative AI *(Jan 2027 – Present)*; previously Field Solution Architect, Generative AI *(Jan 2025 – Dec 2026)*.
- **AWS** *(Jan 2020 – Jan 2025):* Senior Applied Scientist / Senior Data Scientist / Senior AI/ML Solutions Architect.
- **QuantumBlack AI (McKinsey & Company)** *(Nov 2018 – Jan 2020):* Senior Fellow Data Scientist — applied time-series, anomaly detection, and constrained optimization across mining, energy, and biotech.
- **Research & Education:** B.E. Mechanical Engineering (HUST) → Robotics Research (Tohoku University) → Ph.D. Statistical Physics (NTU Singapore) → Wolfram Summer School → Data Scientist & Postdoctoral Fellow (CSIRO).

---

### Contribution Topology

<div align="center">
  <img src="./profile-3d-contrib/profile-google-dual.svg" width="100%" alt="3D GitHub contribution calendar" />
</div>

---

### External Interfaces

<div align="center">
  <br/>
  <a href="https://www.linkedin.com/in/sunbc0120">
    <img src="./assets/social/linkedin-terminal.svg" width="390" alt="Connect with Baichuan Sun on LinkedIn" />
  </a>
  <a href="https://scholar.google.com/citations?user=z4j3xxUAAAAJ&amp;hl=en">
    <img src="./assets/social/scholar-terminal.svg" width="390" alt="View Baichuan Sun on Google Scholar" />
  </a>
  <br/>
  <a href="https://stackoverflow.com/users/3317548/b-sun">
    <img src="./assets/social/stackoverflow-terminal.svg" width="390" alt="View Baichuan Sun on Stack Overflow" />
  </a>
  <a href="https://www.instagram.com/sunbc0120">
    <img src="./assets/social/instagram-terminal.svg" width="390" alt="Follow Baichuan Sun on Instagram" />
  </a>
</div>

---

<p align="center"><sub>Views expressed here are my own and do not represent those of my employer.</sub></p>
