<div align="center">

# Salah Yacoub

**AI Systems Engineer · QA Automation & AI Evals Architect · Cybersecurity Analyst**

Ottawa, ON, Canada · 14+ Years Delivering Production AI, Quality & Secure Enterprise Systems

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salah%20Yacoub-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salah-abualhoul)
[![Email](https://img.shields.io/badge/Email-salah.abualhoul%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:salah.abualhoul@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-alhoulsy0-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alhoulsy0)

</div>

---

## About

Engineering leader and hands-on builder specializing at the intersection of **Production AI Systems**, **Automated Quality & LLM Evaluation**, and **Application & AI Security**. I design measurable, tested, and security-hardened software across enterprise cloud and edge environments.

- **AI Systems & Agentic Engineering**: Zero-trust RAG architectures on GCP (`Vertex AI`, `Cloud Run`, isolated VPCs), hybrid retrieval (`Dense` + `BM25` + `RRF` + `Cross-Encoder` re-ranking), domain LoRA fine-tuning (`Llama 3.2` / `Unsloth` / 4-bit quantization via `Ollama` & `vLLM`), real-time computer vision (`PyTorch` / `OpenCV`), and **Model Context Protocol (MCP)** servers.
- **AI Evaluation & Quality Engineering**: Continuous LLM evaluation and explainability pipelines (**Ragas**, **DeepEval**, **SHAP**, **LIME**) aligned with **NIST AI RMF** & **ISO/IEC 42001**, paired with enterprise test automation frameworks (**Playwright**, **Pytest**, **Appium**, **Cypress**, **Selenium**) and shift-left CI/CD quality gates.
- **Cybersecurity & DevSecOps**: OWASP LLM Top 10 & agentic security reviews, MCP tool-poisoning defense, REST API penetration testing (`Burp Suite`, `Kali Linux`), secure communications (`PKI`, `mTLS`), threat modeling, and automated CI security gates.

---

## Selected Engineering Impact

| Domain | Outcome |
| :--- | :--- |
| **Zero-Trust Enterprise RAG** | Sub-**800ms** retrieval latency across **50,000+** proprietary documents inside zero-data-egress VPCs |
| **Hybrid Search & Re-Ranking** | Reduced hallucinations by **38%** and lifted **MRR@5 from 0.72 to 0.91** (Dense + BM25 + RRF + Cross-Encoder) |
| **Edge / Local LLM Optimization** | Cut model memory footprint by **65%** via LoRA + 4-bit quantization (`Llama 3.2 3B`, `Unsloth`, `Ollama`, `vLLM`) |
| **Test Automation & CI/CD** | Expanded regression coverage from **35% to 88%** and cut release cycles from **4 days to 4 hours** |
| **Enterprise Governance & Scale** | Led quality governance, TMMi assessments, and security architecture for platforms processing **$2B+** in transactions |

---

## Engineering Approach

```mermaid
flowchart LR
    A[Agent Skills & Specs] --> B[AI / RAG / MCP Systems]
    B --> C[Automated QA & LLM Evals]
    C --> D[OWASP LLM & AppSec Gates]
    D --> E[CI/CD & Production Telemetry]
    E -->|Regression & Eval Feedback| A
```

---

## Core Technical Stack

| Domain | Technologies & Standards |
| :--- | :--- |
| **AI / ML & Agentic Systems** | `Python` · `PyTorch` · `TensorFlow` · `OpenCV` · `LangChain` · `Llama / Unsloth` · `Ollama` · `vLLM` · `MCP` · `Vertex AI (GCP)` |
| **AI Evals & QA Automation** | `Ragas` · `DeepEval` · `SHAP / LIME` · `Playwright` · `Pytest` · `Appium` · `Cypress` · `Selenium` · `Allure` |
| **Cybersecurity & DevSecOps** | `OWASP LLM Top 10` · `NIST AI RMF` · `ISO/IEC 42001` · `Burp Suite` · `Kali Linux` · `PKI / mTLS` · `Docker` · `GitHub Actions` · `Azure DevOps` · `Jenkins` |
| **Full-Stack & Mobile** | `TypeScript` · `Next.js` · `FastAPI` · `Node.js` · `Flutter / Dart` · `PostgreSQL` · `SQL` |

---

## Featured Repositories

| Project | Focus | Stack | Status |
| :--- | :--- | :--- | :---: |
| **[venture-os](https://github.com/alhoulsy0/venture-os)** ([Live Demo](https://alhoulsy0.github.io/venture-os/)) | 8-department, 32-agent Autonomous Startup OS & Spatial Command Center (`Orchestrator/Expert/Senior/Junior`, QA/SecOps Gates, HR, Finance & Cloud Run) | `AI Agents` `React 19` `TypeScript` | [![CI](https://github.com/alhoulsy0/venture-os/actions/workflows/ci.yml/badge.svg)](https://github.com/alhoulsy0/venture-os/actions/workflows/ci.yml) |
| **[mcp-shield-scanner](https://github.com/alhoulsy0/mcp-shield-scanner)** | Zero-dependency AST & manifest security auditor for MCP servers & AI agent tools detecting tool poisoning, prompt injection & shell injection with SARIF 2.1.0 export (`v0.1.0`) | `MCP Security` `OWASP LLM` `SARIF` | [![CI](https://github.com/alhoulsy0/mcp-shield-scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/alhoulsy0/mcp-shield-scanner/actions/workflows/ci.yml) |
| **[rag-quality-gate](https://github.com/alhoulsy0/rag-quality-gate)** | Deterministic Hybrid Search RAG engine (`BM25` + `TF-IDF Cosine` + `RRF`) paired with automated MRR@5, Recall@5, Faithfulness & P95 latency CI/CD quality gates (`v0.1.0`) | `RAG` `LLM Evals` `Pytest` | [![CI](https://github.com/alhoulsy0/rag-quality-gate/actions/workflows/ci.yml/badge.svg)](https://github.com/alhoulsy0/rag-quality-gate/actions/workflows/ci.yml) |
| **[mcp-qa-guardian](https://github.com/alhoulsy0/mcp-qa-guardian)** | JSON-RPC 2.0 MCP tool server & autonomous OpenAPI 3.x contract QA agent generating happy-path & negative test matrices and PR Markdown reports (`v0.1.0`) | `MCP` `OpenAPI` `QA Automation` | [![CI](https://github.com/alhoulsy0/mcp-qa-guardian/actions/workflows/ci.yml/badge.svg)](https://github.com/alhoulsy0/mcp-qa-guardian/actions/workflows/ci.yml) |
| **[llm-redteam-ci](https://github.com/alhoulsy0/llm-redteam-ci)** | Automated OWASP LLM Top 10 & NIST AI RMF adversarial red-teaming harness for CI/CD testing prompt injection, system prompt leakage & PII disclosure (`v0.1.0`) | `OWASP LLM` `Red Teaming` `CI/CD` | [![CI](https://github.com/alhoulsy0/llm-redteam-ci/actions/workflows/ci.yml/badge.svg)](https://github.com/alhoulsy0/llm-redteam-ci/actions/workflows/ci.yml) |
| **[agent-skills-qa-sec](https://github.com/alhoulsy0/agent-skills-qa-sec)** | Cross-agent `SKILL.md` library for QA Automation, RAG Evals, OWASP LLM Security & CI Gates + Python Security Validator CLI (`v0.1.0`) | `Agent Skills` `Python` `Pytest` | [![CI](https://github.com/alhoulsy0/agent-skills-qa-sec/actions/workflows/ci.yml/badge.svg)](https://github.com/alhoulsy0/agent-skills-qa-sec/actions/workflows/ci.yml) |
| **[Cliff-Walking-RL](https://github.com/alhoulsy0/Cliff-Walking-RL)** | Modular, deterministic Q-Learning reinforcement learning framework (Sutton & Barto) with CLI and convergence test suite | `Python` `NumPy` `Pytest` | [![CI](https://github.com/alhoulsy0/Cliff-Walking-RL/actions/workflows/ci.yml/badge.svg)](https://github.com/alhoulsy0/Cliff-Walking-RL/actions/workflows/ci.yml) |
| **[sme-ai-risk-demo](https://github.com/alhoulsy0/sme-ai-risk-demo)** | AI-assisted SME risk assessment and compliance evaluation web application | `TypeScript` `Next.js` `AI` | Active |
| **[vision-core-morphology-toolkit](https://github.com/alhoulsy0/vision-core-morphology-toolkit)** | Structural computer vision toolkit featuring Canny edge detection, Sobel operators & morphological analysis | `Python` `OpenCV` | Active |
| **[flower-classification-pytorch](https://github.com/alhoulsy0/flower-classification-pytorch)** | Transfer learning image classification pipeline built with MobileNetV2 | `PyTorch` `CV` | Active |
| **[opencv-env-diagnostics](https://github.com/alhoulsy0/opencv-env-diagnostics)** | Diagnostic utility verifying OpenCV builds, OpenCL acceleration & runtime configuration | `Python` `OpenCV` `OpenCL` | Active |
| **[legal-property-management](https://github.com/alhoulsy0/legal-property-management)** | Full-stack legal and property management workflow platform | `TypeScript` `Next.js` | Active |

---

## Career Snapshot

| Period | Role | Organization | Highlights |
| :--- | :--- | :--- | :--- |
| **2026 – Present** | **AI Systems & AI Quality Engineer** | D2D Analytics *(Ottawa, ON)* | Zero-Trust RAG on GCP Vertex AI, LoRA fine-tuning, MCP servers, Ragas/DeepEval continuous evaluation, Vision XR |
| **2024 – 2025** | **Technical Project Lead** | Jodayn for IT *(Remote)* | Engineering governance, TMMi maturity assessments, PKI/mTLS security, threat modeling & enterprise platforms |
| **2016 – 2023** | **Lead / Senior Automation Engineer** | Jodayn for IT | Cross-platform automation (`Playwright`, `Cypress`, `Appium`, `Pytest`), CI/CD quality gates & REST API pentesting |
| **2011 – 2016** | **Senior / Automation Test Engineer** | CUBIC Arts Tech · LG Electronics R&D | Web, mobile & embedded Android firmware test automation, latency benchmarking & defect workflows |

---

## Education & Certifications

- **M.Sc. Computer Science** — Universiti Sultan Zainal Abidin (UniSZA)
- **Graduate Certificate — AI Software Development (Honours)** — Algonquin College, Ottawa
- **Graduate Certificate — Cybersecurity Analysis (Honours)** — Algonquin College, Ottawa
- **B.Eng. Telecommunications Engineering** — Yarmouk University

**Certifications**: `ISTQB Test Manager & Analyst` · `TMMi Accredited Test Process Improver` · `PSM I` · `DevOps Foundation` · `ITIL 4`

---

<div align="center">

![GitHub Streak](https://streak-stats.demolab.com?user=alhoulsy0&theme=transparent&hide_border=true&ring=2F81F7&fire=2F81F7&currStreakLabel=2F81F7)

*Always happy to connect on AI Systems, Agent Skills, LLM Evaluations, QA Architecture, and AI Security.*

</div>
