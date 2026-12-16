<div align="center">

<img src="assets/cover.svg" width="100%" alt="An ink-wash comic panel at 2 AM. It cracks open and an ink-blot creature named Maybe peeks through the gap. Caption: I build systems that aren't allowed to guess.">

### Sushma Varma — AI / LLM Engineer

Mumbai, India &nbsp;·&nbsp; [Portfolio](https://portfolio-delta-seven-meqmzggcrf.vercel.app/) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/sushmavarma) &nbsp;·&nbsp; sushvarma2@gmail.com

</div>

<br>

**Three things worth knowing without clicking anything:**

| | |
|---|---|
| **100,000+** | daily users served by a multilingual banking assistant I built (90% intent-routing / translation accuracy) |
| **22s → ~45ms** | warm-query latency cut on a 24,000+ vector multi-tenant corpus — a cached layer, not a bigger machine[^1] |
| **45** | security-and-correctness regression tests I added after leading a full remediation pass (auth gaps, SSRF, cross-tenant isolation) |

[^1]: I built the eval harness that measured this. Ask and I'll walk through it — see [`Is the 489x number real?`](#ask_maybe) below.

<details>
<summary><b>Pick your route</b> — recruiter, engineer, or founder</summary>
<br>

**Recruiter / hiring manager —** 1.7 years, first AI hire at my current company, built the infrastructure layer solo, currently serving 100,000+ daily users in production. Contact's above, I respond fast.

**Engineer evaluating the work —** the four claims below are real projects with real code behind them, not badges. I'd rather you push back on an architecture call than take one at face value.

**Founder / thinking about AI for your product —** I build the unglamorous 80% (retrieval quality, fallback behavior, auth, cost control) that makes the flashy 20% trustworthy enough to actually launch.

</details>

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

<img src="assets/maybe-icon.svg" align="left" width="32" alt="Maybe, a small ink-blot creature"> &nbsp;**Maybe** is an ink blot that fills every blank with a confident guess. It's never run a query, read a diff, or waited on a retry — it just guesses, fast and sure of itself. Four claims about how I actually build follow. Maybe guesses first. Then you can check.

<br clear="left">
<br>

### Round 1 — does the router even need the model?

> **Maybe guesses:** *"Obviously the LLM decides which retrieval path to take — that's what LLMs are for."*

<details>
<summary><b>Trust it</b></summary>
<br>

Sounds reasonable. Most RAG demos route that way.

</details>

<details>
<summary><b>Check the source</b></summary>
<br>

Maybe's wrong. In **SPACY**, a RAG system over the 297-page NASA Systems Engineering Handbook, the choice between the fast "Direct RAG" path and the slower "Agentic" rewrite→retrieve→grade→generate path happens in **pure Python** — keyword matching, an ambiguity check, and a FAISS similarity probe. Zero LLM calls spent deciding what to do before doing it.

**Project:** personal, public — [`SushVarma/spacy`](https://github.com/SushVarma/spacy)
**Stack:** FAISS · BGE-Large embeddings · Streamlit · runs fully local, no API keys required

</details>

### Round 2 — what happens with no API key?

> **Maybe guesses:** *"Nothing. No key, no run — that's how every demo works."*

<details>
<summary><b>Trust it</b></summary>
<br>

Fair assumption. A lot of them do fail that way.

</details>

<details>
<summary><b>Check the source</b></summary>
<br>

Not this one. **renew_intel** (Renewal Intelligence Engine) scores at-risk B2B accounts from six messy data sources. With no `HF_TOKEN` set, the LLM client falls back to deterministic offline heuristics and the full pipeline still runs end-to-end, writing the same JSON report and HTML dashboard. Add the token later and the identical code path calls the real model — no rewrite.

**Project:** personal, public — [`SushVarma/renew_intel`](https://github.com/SushVarma/renew_intel)
**Stack:** Python, pandas, Hugging Face · CLI + self-contained HTML dashboard

</details>

### Round 3 — does "it works" mean anything?

> **Maybe guesses:** *"Looks fine to me — ran it once, nothing crashed."*

<details>
<summary><b>Trust it</b></summary>
<br>

Eyeballing five outputs is how most people check this. Can't blame it.

</details>

<details>
<summary><b>Check the source</b></summary>
<br>

**evalops** is a golden-dataset regression harness — unit tests, but for retrieval and generation quality. Shrinking one slice of a generation prompt (simulating a broken truncation) measurably drops faithfulness from 0.297 to 0.024 and answer-relevance from 0.788 to 0.084, flips both to `FAIL`, and the CI command exits 1. That's not a vibe check, it's a build gate.

**Project:** personal, public — [`SushVarma/evalops`](https://github.com/SushVarma/evalops)
**Stack:** Hugging Face Inference API (Qwen2.5-7B-Instruct) as LLM-judge · FastAPI · golden-dataset CLI

</details>

### Round 4 — who's actually answering?

> **Maybe guesses:** *"The AI, obviously — it's a chatbot, it answers from what it knows."*

<details>
<summary><b>Trust it</b></summary>
<br>

That's what most chatbots do, and it's exactly why they get things confidently wrong.

</details>

<details>
<summary><b>Check the source</b></summary>
<br>

**AI Service Concierge** answers employee-benefits questions over WhatsApp/web. The model only classifies intent and phrases replies — identity, eligibility, availability, and booking are *always* resolved by backend APIs, never by the LLM's own "knowledge." Anything ambiguous, failed, or out-of-scope escalates to a human, and every action is written to an append-only audit trail.

**Project:** personal, public — [`SushVarma/AI-Service-Concierge`](https://github.com/SushVarma/AI-Service-Concierge)
**Stack:** FastAPI · provider-agnostic LLM (mock / Qwen2.5) · rule-based escalation + audit log

</details>

<br>

<a name="ask_maybe"></a>
<img src="assets/maybe-icon.svg" align="left" width="32" alt="Maybe, a small ink-blot creature"> &nbsp;

## Ask Maybe

<br clear="left">

Pick one and Maybe answers from a fixed, verified set — or says "I don't know," honestly, for anything else.

> [!TIP]
> A [GitHub Action](.github/workflows/ask-maybe.yml) replies and closes the issue automatically. The question is matched against an allowlist by exact lookup — never run as code, never interpolated into a shell command.

<div align="center">

**[Ask Maybe a question](https://github.com/SushVarma/SushVarma/issues/new?template=ask-maybe.yml)**

</div>

<sub>The five preset questions and what they open onto: `nlucron` (private company infra), the "deterministic core" principle, the 489x metric above, role availability, and what's in `Unindexed` below.</sub>

---

## Unindexed

Not a claim, not a metric — just the part that doesn't get retrieved:

*I protect my sleep on purpose. I've shipped better code at 9am after real rest than at midnight running on nothing, and I plan around that.*

*Webtoons and dramas, most days — my actual unwind, not a filler hobbies line.*

*Picking up Japanese (N5) and Korean (A1) — partly the dramas' fault, partly just liking the process of getting good at something slowly.*

*Family time is non-negotiable — it's where I recharge, not where I fit work in around.*

<img src="assets/unindexed.svg" width="100%" alt="A mostly blank comic panel with one faint ink smudge in the corner. Caption: not everything is for retrieval.">

---

<details>
<summary><b>Architecture, if you want it</b> — the pattern behind <code>nlucron</code>, my company's shared RAG backbone</summary>
<br>

```mermaid
flowchart LR
    A[Ingest: PDF / DOCX / image / web] --> B[OCR + semantic chunking]
    B --> C[Embed — pluggable provider]
    C --> D{Vector layer}
    D -->|live serving| E[(Qdrant · ANN)]
    D -->|durable + fallback| F[(MongoDB)]
    E --> G[Retrieve + rerank + fuse]
    F -.emergency scan.-> G
    G --> H[LLM generation — provider-agnostic]
    H --> I[Streamed, guarded, audited response]

    style E fill:#00D9FF,color:#000
    style F fill:#4CAF50,color:#000
    style H fill:#FF6B6B,color:#000
```

```python
# Illustrative — the shape of a pattern I've implemented across
# nlucron and the public projects above. Not literal production code.

class LLMFactory:
    """One switch to move a feature between providers — no rewrite,
    no redeploy of anything except an env var."""

    def __init__(self, feature: str):
        self.provider = settings.model_for(feature)  # "bedrock" | "huggingface" | "mock"

    def get_llm(self) -> LLMProvider:
        match self.provider:
            case "bedrock":
                return NovaLLM(model_id=settings.NOVA_MODEL_ID)
            case "huggingface":
                return HFLLM(model_id=settings.HF_MODEL_ID)
            case _:
                return MockLLM()  # every project I ship runs with zero API keys
```

> [!IMPORTANT]
> This snippet is illustrative of the pattern, not a copy-paste of `nlucron`, which is private company code — no link to give.

</details>

<details>
<summary><b>Stack</b></summary>
<br>

**Intelligence** — LLMs (Bedrock Nova, Qwen2.5, OpenAI, Claude), RAG, structured/schema-validated generation
**AI Systems** — Agentic workflows (planner/summarizer/manager), tool calling, session memory, retrieval evaluation (recall@k, MRR, hit-rate)
**ML / Multimodal** — TensorFlow, PyTorch, on-device vision, Whisper STT, Piper TTS
**Backend** — Python, FastAPI, REST API design, async job orchestration
**Data** — MongoDB, Qdrant, Weaviate, FAISS, ChromaDB, Redis
**Infrastructure** — Docker, AWS (EC2, Bedrock, SSM), GitHub Actions + OIDC CI/CD, Trivy scanning

</details>

<details>
<summary><b>Certifications</b></summary>
<br>

- [LangGraph Essentials](https://academy.langchain.com/certificates/vvxhz5nfrx)
- [Deep Agents](https://academy.langchain.com/certificates/vlfamvs87y)
- [Conversational AI Compliance](https://www.credly.com/badges/522e5bea-be60-4fe0-aaf0-315ad22a9a20/public_url)
- [Secure AI/ML Development](https://www.credly.com/badges/24f607d6-cf29-45da-a463-7a7eb543db91/public_url)
- [Ethics in AI](https://www.credly.com/badges/2ea5839f-b572-4968-a9c5-45dc57a07af0/public_url)

</details>

<div align="center">

**sushvarma2@gmail.com** &nbsp;|&nbsp; [LinkedIn](https://linkedin.com/in/sushmavarma) &nbsp;|&nbsp; [Portfolio](https://portfolio-delta-seven-meqmzggcrf.vercel.app/) &nbsp;|&nbsp; [GitHub](https://github.com/SushVarma)

<sub>Full history of the previous README — stats widgets, badges, and all — is kept at <a href="README.previous.md">README.previous.md</a>.</sub>

</div>
