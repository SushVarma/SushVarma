<div align="center">

<img src="assets/cover.svg" width="100%" alt="An ink-wash comic panel at 2 AM. It cracks open and an ink-blot creature named Maybe peeks through the gap. Caption: I build systems that aren't allowed to guess.">

# Sushma Varma
### AI / LLM Engineer

Mumbai, India &nbsp;·&nbsp; [Portfolio](https://portfolio-delta-seven-meqmzggcrf.vercel.app/) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/sushmavarma) &nbsp;·&nbsp; sushvarma2@gmail.com

</div>

<br>

**Three things worth knowing without clicking anything:**

| | |
|---|---|
| **100,000+** | daily users served by a multilingual banking assistant I built (90% intent-routing / translation accuracy) |
| **22s → ~45ms** | warm-query latency cut on a 24,000+ vector multi-tenant corpus — a cached layer, not a bigger machine. I built the eval harness that measured it and can walk through the methodology |
| **45** | security-and-correctness regression tests I added after leading a full remediation pass (auth gaps, SSRF, cross-tenant isolation) |

<img src="assets/maybe-icon.svg" align="left" width="28" alt="Maybe, a small ink-blot creature"> &nbsp;**Pick your route** — recruiter, engineer, or founder

<br clear="left">

| Route | |
|---|---|
| **Recruiter / hiring manager** | 1.7 years, first AI hire at my current company, built the infrastructure layer solo, currently serving 100,000+ daily users in production. Contact's above, I respond fast. |
| **Engineer evaluating the work** | The projects below are real, with real code behind them, not badges. I'd rather you push back on an architecture call than take one at face value. |
| **Founder / thinking about AI for your product** | I build the unglamorous 80% (retrieval quality, fallback behavior, auth, cost control) that makes the flashy 20% trustworthy enough to actually launch. |

<br>

<div align="center">

```
❯ curl -s https://api.sushmavarma.dev/v1/engineer | jq
```

```json
{
  "id": "sushma-varma",
  "role": "AI / LLM Engineer",
  "capabilities": ["retrieval-augmented-generation", "multi-tenant-architecture", "agentic-orchestration", "provider-agnostic-routing"],
  "fallback_mode": "graceful — never hard-fails without a key",
  "human_in_the_loop": true
}
```

</div>

---

## Stack

| Layer | |
|---|---|
| **Intelligence** | LLMs (Bedrock Nova, Qwen2.5, OpenAI, Claude), RAG, structured/schema-validated generation |
| **AI Systems** | Agentic workflows (planner/summarizer/manager), tool calling, session memory, retrieval evaluation (recall@k, MRR, hit-rate) |
| **ML / Multimodal** | TensorFlow, PyTorch, on-device vision, Whisper STT, Piper TTS |
| **Backend** | Python, FastAPI, REST API design, async job orchestration |
| **Data** | MongoDB, Qdrant, Weaviate, FAISS, ChromaDB, Redis |
| **Infrastructure** | Docker, AWS (EC2, Bedrock, SSM), GitHub Actions + OIDC CI/CD, Trivy scanning |

---

## Projects

All personal, public work — not company code. Click a name for the repo.

| Project | What it does | Stack |
|---|---|---|
| **[SPACY](https://github.com/SushVarma/spacy)** | A RAG system over the 297-page NASA Systems Engineering Handbook. The choice between a fast "Direct RAG" path and a slower "Agentic" rewrite→retrieve→grade→generate path is made in pure Python — keyword matching, an ambiguity check, a FAISS similarity probe. No LLM call spent deciding what to do before doing it. | FAISS · BGE-Large embeddings · Streamlit · fully local, no API keys |
| **[renew_intel](https://github.com/SushVarma/renew_intel)** | Scores at-risk B2B renewal accounts from six messy data sources. With no `HF_TOKEN` set, the LLM client falls back to deterministic offline heuristics and the full pipeline still runs end-to-end; add the token later and the identical code path calls the real model. | Python · pandas · Hugging Face · CLI + self-contained HTML dashboard |
| **[evalops](https://github.com/SushVarma/evalops)** | A golden-dataset regression harness for RAG/agentic systems. Shrinking one slice of a generation prompt measurably drops faithfulness from 0.297 to 0.024 and answer-relevance from 0.788 to 0.084, flips both to `FAIL`, and the CI command exits 1 — a build gate, not a vibe check. | Hugging Face Inference API (Qwen2.5-7B-Instruct) as LLM-judge · FastAPI · golden-dataset CLI |
| **[AI Service Concierge](https://github.com/SushVarma/AI-Service-Concierge)** | Answers employee-benefits questions over WhatsApp/web. The model only classifies intent and phrases replies — identity, eligibility, availability, and booking are always resolved by backend APIs, never the model's own "knowledge." Anything ambiguous escalates to a human, with every action logged to an audit trail. | FastAPI · provider-agnostic LLM (mock / Qwen2.5) · rule-based escalation + audit log |

<img src="assets/unindexed.svg" width="100%" alt="A mostly blank comic panel with one faint ink smudge in the corner. Caption: not everything is for retrieval.">

---

## Certifications

**LangChain Academy**
- [LangGraph Essentials](https://academy.langchain.com/certificates/vvxhz5nfrx)
- [Deep Agents](https://academy.langchain.com/certificates/vlfamvs87y)

**Credly**
- [Conversational AI Compliance](https://www.credly.com/badges/522e5bea-be60-4fe0-aaf0-315ad22a9a20/public_url)
- [Secure AI/ML Development](https://www.credly.com/badges/24f607d6-cf29-45da-a463-7a7eb543db91/public_url)
- [Ethics in AI](https://www.credly.com/badges/2ea5839f-b572-4968-a9c5-45dc57a07af0/public_url)

---

<div align="center">

**sushvarma2@gmail.com** &nbsp;|&nbsp; [LinkedIn](https://linkedin.com/in/sushmavarma) &nbsp;|&nbsp; [Portfolio](https://portfolio-delta-seven-meqmzggcrf.vercel.app/) &nbsp;|&nbsp; [GitHub](https://github.com/SushVarma)

</div>

<br>

<img src="assets/closing.svg" width="100%" alt="A comic panel at night, seam nearly closed, with only a thin sliver of the ink-blot creature Maybe still visible at the crack.">
