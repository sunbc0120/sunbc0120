<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img src="./assets/hero-light.svg" width="100%" alt="Baichuan Sun, Ph.D. — Forward Deployed Engineer, Generative AI at Google Cloud (Melbourne, Australia)" />
</picture>

<p>
  <a href="https://www.linkedin.com/in/sunbc0120"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pills/linkedin-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pills/linkedin-light.svg" /><img src="./assets/pills/linkedin-light.svg" height="30" alt="LinkedIn" /></picture></a> &nbsp;
  <a href="https://scholar.google.com/citations?user=z4j3xxUAAAAJ&amp;hl=en"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pills/scholar-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pills/scholar-light.svg" /><img src="./assets/pills/scholar-light.svg" height="30" alt="Google Scholar" /></picture></a> &nbsp;
  <a href="https://orcid.org/0000-0002-6635-2549"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pills/orcid-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pills/orcid-light.svg" /><img src="./assets/pills/orcid-light.svg" height="30" alt="ORCID" /></picture></a> &nbsp;
  <a href="https://github.com/sunbc0120/b200-nemo-rl"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pills/b200-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pills/b200-light.svg" /><img src="./assets/pills/b200-light.svg" height="30" alt="b200-nemo-rl repository" /></picture></a> &nbsp;
  <a href="https://github.com/awslabs/amazon-denseclus"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pills/denseclus-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pills/denseclus-light.svg" /><img src="./assets/pills/denseclus-light.svg" height="30" alt="amazon-denseclus repository" /></picture></a>
</p>

Statistical physicist turned software and ML systems engineer based in Melbourne, Australia. I partner with enterprise engineering teams and technology leaders to take high-stakes AI initiatives — distributed compute, post-training, regulated agents, and decisioning platforms — from ambiguous problem statement to tested, operable, governed production systems.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/metrics-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/metrics-light.svg" />
  <img src="./assets/metrics-light.svg" width="100%" alt="Selected public milestones: 138K+ DenseClus PyPI downloads, +6.2 pp Gemma 3 1B MATH-500 lift, GTC 2026 referenced and featured in two Google Cloud Blog roundups, MBIE 2027 independent panel member" />
</picture>

<br/>

### Selected Work

<table>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tags/ai-infra-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/tags/ai-infra-light.svg" /><img src="./assets/tags/ai-infra-light.svg" height="22" alt="AI Infra · Post-Training" /></picture><br/>
      <b>Multi-Node RL on GKE &amp; H200/B200</b><br/>
      Built reproducible distributed GRPO pipelines for open-weight models, resolved an upstream checkpoint bug, and lifted zero-shot MATH-500 Pass@1 on Gemma 3 1B from 40.2% to 46.4% (<b>+6.2 pp</b>).<br/>
      <sub><a href="https://github.com/sunbc0120/b200-nemo-rl">b200-nemo-rl</a> · <a href="https://github.com/NVIDIA-NeMo/RL/issues/2029">NVIDIA-NeMo/RL #2029</a> · <a href="https://discuss.google.dev/t/scale-gemma-3-rl-on-gke-with-nemo-rl-custom-computeclasses-and-8-nic-rdma/412994">Guide ↗</a></sub>
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tags/migration-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/tags/migration-light.svg" /><img src="./assets/tags/migration-light.svg" height="22" alt="Platform Migration" /></picture><br/>
      <b>Elastic GPU Compute Recovery</b><br/>
      Led the hands-on recovery of a large-scale computer-vision workload migration by untangling coupled Conda, CUDA, and Ray dependencies onto elastic Kubernetes clusters with H200 scheduling.<br/>
      <sub>GKE · Ray · Dynamic Workload Scheduler (DWS) · CUDA</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tags/decisioning-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/tags/decisioning-light.svg" /><img src="./assets/tags/decisioning-light.svg" height="22" alt="Enterprise Decisioning" /></picture><br/>
      <b>Retail Forecasting &amp; Optimization</b><br/>
      Built a full-stack planning and agentic platform pairing foundation-model forecasts, causal uplift, and constrained optimization with overnight batch pre-staging to control latency and cost.<br/>
      <sub>BigQuery / TimesFM · DoubleML · OR-Tools CP-SAT · Evals</sub>
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tags/banking-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/tags/banking-light.svg" /><img src="./assets/tags/banking-light.svg" height="22" alt="Regulated Banking" /></picture><br/>
      <b>Sovereign Document &amp; Agent Workflows</b><br/>
      Engineered data-sovereign multi-agent verification and a remote FastMCP parallel multimodal OCR service under strict Australian data-residency, auditability, and fail-closed IAM controls.<br/>
      <sub>Vertex AI Agent Engine · ADK · FastMCP · Cloud Run</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tags/security-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/tags/security-light.svg" /><img src="./assets/tags/security-light.svg" height="22" alt="Security &amp; Upstream" /></picture><br/>
      <b>Customer-Perimeter AI Assistant</b><br/>
      Pair-coded inside a customer engineering environment to ship a guarded blended-search assistant with CMEK controls; escalated field gaps into official cloud documentation and a Terraform provider fix.<br/>
      <sub>Blended Search · CMEK · Terraform (IaC) · Guardrails</sub>
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tags/realtime-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/tags/realtime-light.svg" /><img src="./assets/tags/realtime-light.svg" height="22" alt="Real-Time &amp; Auth" /></picture><br/>
      <b>Multimodal Streaming &amp; Auth Proxy</b><br/>
      Built a reusable async WebSocket authentication and revocation proxy (cleanly retired once native ephemeral tokens launched), alongside low-latency generative UI and bidirectional audio patterns.<br/>
      <sub>Python · FastAPI · OAuth 2.0 / JWT · Firestore · Gemini Live API</sub>
    </td>
  </tr>
</table>

<sub>Customer identities and confidential commercial details are intentionally omitted.</sub>

<details>
<summary><b>Implementation notes &amp; full technical stack</b></summary>

<br/>

- **Distributed RL Post-Training:** End-to-end multi-node GRPO aligning Gemma 3 with NeMo-RL, Ray on GKE (Custom ComputeClasses, Dynamic Workload Scheduler, 8-NIC GPUDirect-RDMA), PyTorch FSDP2, and vLLM V1. Resolved a FlashInfer compatibility crash, filed an upstream FSDP2 safetensors checkpoint bug report ([NVIDIA-NeMo/RL #2029](https://github.com/NVIDIA-NeMo/RL/issues/2029)), and built deterministic HF-verified checkpoint merging ([`b200-nemo-rl`](https://github.com/sunbc0120/b200-nemo-rl)).
- **Forecasting & Optimization:** BigQuery/TimesFM time-series forecasting, DoubleML causal uplift modeling, OR-Tools CP-SAT constrained optimization, overnight batch pre-staging, and automated test/evaluation harnesses.
- **Security & Real-Time Systems:** Fail-closed IAM and data-residency boundaries on Cloud Run / Vertex AI Agent Engine, IaC-managed CMEK, and Python/FastAPI WebSocket proxying backed by OAuth 2.0, JWT, Firestore revocation, and Terraform.

| Model &amp; Agent Systems | Infrastructure &amp; Distributed Systems | Engineering &amp; Governance |
| :--- | :--- | :--- |
| Gemini · Gemma 3 | GKE · Kubernetes · Ray | Python · FastAPI · Terraform (IaC) |
| GRPO / RL Post-Training (NeMo-RL, VERL) | NVIDIA H200 / B200 · RDMA | Automated evals &amp; hermetic testing |
| PyTorch FSDP2 / DCP · vLLM | Cloud Run · Vertex AI · BigQuery | CMEK, IAM &amp; data residency |
| TimesFM · DoubleML · OR-Tools CP-SAT | Dynamic Workload Scheduler (DWS) | AI unit economics &amp; TCO |
| Multimodal Agents · ADK · FastMCP · Gemini Live API | Cloud Build CI/CD · WebSockets | Security proxies &amp; auditability |

</details>

<br/>

### How I Create Leverage

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Platform &amp; Economics</b><br/>
      Connect model choices directly to accelerator memory hierarchies, scheduling, distributed collectives, security, sovereignty, and unit economics.
    </td>
    <td width="33%" valign="top">
      <b>Execution Through Ambiguity</b><br/>
      Turn competing requirements into clear architectural trade-offs, owning the path from hypothesis to tested, operable software.
    </td>
    <td width="33%" valign="top">
      <b>Reusable Scale</b><br/>
      Convert single-engagement lessons into repeatable reference architectures, upstream fixes, and public technical writing.
    </td>
  </tr>
</table>

<br/>

### Writing, Open Source &amp; Advisory

- **Google Cloud (2026):** Co-authored the pinned practitioner guide [*Scale Gemma 3 RL on GKE with NeMo-RL, Custom ComputeClasses, and 8-NIC RDMA*](https://discuss.google.dev/t/scale-gemma-3-rl-on-gke-with-nemo-rl-custom-computeclasses-and-8-nic-rdma/412994) (featured in Google Cloud Blog's November 2026 [AI infrastructure](https://cloud.google.com/blog/topics/ai-infrastructure/whats-new-in-ai-infrastructure-this-month) and [What's new with Google Cloud](https://cloud.google.com/blog/topics/inside-google-cloud/whats-new-google-cloud) roundups); work referenced in NVIDIA GTC 2026 session [`gtc26-s82359`](https://www.nvidia.com/en-us/on-demand/session/gtc26-s82359/).
- **Amazon DenseClus:** Co-author and [PyPI maintainer](https://pypi.org/project/amazon-denseclus/) of [Amazon DenseClus](https://github.com/awslabs/amazon-denseclus), an AWS Labs package for mixed categorical/numerical clustering via UMAP + HDBSCAN ([138K+ cumulative downloads](https://pepy.tech/projects/amazon-denseclus)).
- **AWS Technical Writing &amp; Media:** Articles on the [AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/author/baichsun/), [AWS Open Source Blog](https://aws.amazon.com/blogs/opensource/author/baichsun/), and [AWS Prescriptive Guidance: ML Production-Ready Pipelines](https://docs.aws.amazon.com/pdfs/prescriptive-guidance/latest/ml-production-ready-pipelines/ml-production-ready-pipelines.pdf); recorded the [Amazon Titan Image Generator demo](https://aws.amazon.com/video/watch/5e67a1e3606/) and an AI-chatbot cloud-efficiency showcase (AWS marketing reported ~3M cross-channel impressions in the first three days).
- **Advisory:** Appointed independent moderation panel member for New Zealand MBIE's Transition Research Fund 2027 (*Technology for Prosperity* — Talent Development).

<br/>

### Career &amp; Background

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/timeline-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/timeline-light.svg" />
  <img src="./assets/timeline-light.svg" width="100%" alt="Career progression: HUST and NTU Ph.D., CSIRO, QuantumBlack, AWS, Google Cloud" />
</picture>

<details>
<summary><b>Full career history &amp; education</b></summary>

<br/>

- **Google Cloud** *(Jan 2025 – Present):* Forward Deployed Engineer, Generative AI *(Jan 2027 – Present)*; previously Field Solution Architect, Generative AI *(Jan 2025 – Dec 2026)*.
- **AWS** *(Jan 2020 – Jan 2025):* Senior Data Scientist / Senior Applied Scientist / Senior AI/ML Solutions Architect.
- **QuantumBlack AI (McKinsey &amp; Company)** *(Nov 2018 – Jan 2020):* Senior Fellow Data Scientist — applied time-series, anomaly detection, and constrained optimization across mining, energy, and biotech.
- **Research &amp; Education:** B.E. Mechanical Engineering (HUST) → Robotics Research (Tohoku University) → Ph.D. Statistical Physics (NTU Singapore) → Wolfram Summer School → Data Scientist &amp; Postdoctoral Fellow (CSIRO).

</details>

---

<p align="center">
  <sub>Most day-to-day work lives in private enterprise repositories; pinned repositories below reflect public contributions.</sub><br/>
  <sub><a href="https://www.linkedin.com/in/sunbc0120">LinkedIn</a> · <a href="https://scholar.google.com/citations?user=z4j3xxUAAAAJ&amp;hl=en">Google Scholar</a> · <a href="https://orcid.org/0000-0002-6635-2549">ORCID</a> · <a href="https://stackoverflow.com/users/3317548/b-sun">Stack Overflow</a></sub><br/>
  <sub>Views expressed here are my own and do not represent those of my employer.</sub>
</p>
