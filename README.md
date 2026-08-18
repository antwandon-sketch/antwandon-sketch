# Anthony Letson — AI Engineer

Building production LLM systems: voice AI agents, structured-output classifiers, and the eval/observability infrastructure that proves they actually work. I'd rather show you the bug list than pretend there wasn't one — every project below ships with the real failure it hit and the number that shows it's fixed.

Austin, TX. Open to AI Engineer / Applied AI Engineer / Forward Deployed Engineer roles, especially conversational/voice AI teams.

---

### 🎙️ [ai-consulting-lab](https://github.com/antwandon-sketch/ai-consulting-lab) — AI Voice Agent for Missed-Call Recovery
A live voice agent that answers real phone calls for home-service businesses (HVAC, plumbing, electrical, roofing) — qualifies the job, books it, and confirms verbally, on a real phone number, not a browser demo.

- **Stack**: Retell AI · ElevenLabs · Claude Sonnet 5 · Voyage AI/Chroma (RAG) · custom FastMCP server · Flask/Neon/Stripe
- **Hardest bug**: in a live production call, the model satisfied a "required" schema field by sending the literal string `"UNKNOWN"` instead of asking the caller for their name — now has a dedicated regression suite (`TestPlaceholderValues`).
- **Proof it works**: live, end-to-end on a real phone number — booking, persistence, and Stripe billing all proven, not demoed.

### 📧 [claims-triage-agent](https://github.com/antwandon-sketch/claims-triage-agent) — Claims Email Triage Agent
Classifies inbound insurance-agency emails (category, urgency, key facts) and drafts/escalates accordingly — the eval/observability companion to the voice agent above.

- **Hardest bug**: v8 and v9 each fixed one failing case and broke another nearby. v10 fixed the original but introduced a new regression. v11 root-caused it across five rounds of controlled testing (including a 4×2×10 factorial) to a single self-referential sentence in the prompt — removed it, fixed both issues at once.
- **Proof it works**: 57-case hand-labeled golden set, strict 26/31 train-holdout split. v11: category 96.5–98.2%, urgency 89.5–91.2%, action 96.5–98.2%. Safety-critical harness: 10/10, zero false negatives, across three prompt versions.
- **Disclosed, not hidden**: a prompt-injection stress harness holds 3/6 clean — a known, pre-existing gap, flagged rather than swept under the rug.

### 🎯 [lead-gen-orchestrator](https://github.com/antwandon-sketch/lead-gen-orchestrator) — Multi-Agent Lead-Gen Orchestrator
An orchestrator-worker system that finds, independently verifies, and risk-screens home-service prospects near Georgetown, TX, and drafts outreach for human-approved candidates only.

- **Hardest design problem**: how to guarantee outreach never fabricates a claim. Solved by making drafting substitute name/company into three fixed, human-approved templates, with a backend check that rejects any added or reworded sentence — enforcement, not a prompt instruction.
- **Proof it works**: no autonomous send capability exists anywhere in the codebase, at any stage — a permanent architectural constraint, not a v1 limitation. Every run logs cost, tokens, and search calls, targeting ~$0.08–0.12/prospect under a hard cost ceiling.

### 📄 [legal-doc-agent](https://github.com/antwandon-sketch/legal-doc-agent) — Contract Clause Extraction
Structured clause extraction over CUAD (510 real contracts, 41 categories), with citation validation that makes it structurally impossible for an approved finding to cite text that isn't actually in the source document.

- **Hardest bug**: the model would cite topically-adjacent-but-wrong text instead of abstaining. Two fix attempts — few-shot helped precision/F1 but not recall enough to clear the bar — closed as a known, documented limitation rather than chased indefinitely.
- **Proof it works**: LLM extractor on an 18-contract stratified sample (all 40 test-set categories): P=0.313, R=0.438, F1=0.398. Best "watch it work" artifact of all five: a live two-act adversarial demo where a real model call correctly abstains on an unaddressed clause (caught by the confidence gate, not the validator), and a deliberately corrupted citation is blocked server-side.

### 🏗️ [permit-status-agent](https://github.com/antwandon-sketch/permit-status-agent) — Electrical Permit Status MCP Server
An MCP server that checks electrical permit status and inspection history on Leander, TX's real citizen portal — no public API exists, so it talks to the portal's actual internal JSON API, reverse-engineered by driving the site and reading its own network traffic.

- **Hardest find**: four undocumented tenant headers required on every request, injected client-side by the portal's own Angular app via an interceptor — invisible unless you watch real network traffic.
- **Proof it works**: 70 live calls against real portal data, 90.0% success rate, results classified into 7 failure categories rather than one pass/fail number. One live bug fix took a bare-street-name search from 4/9 permits found to 9/9.

---

### The throughline

Every project above pairs a working system with a real eval: hand-labeled datasets, live-call success rates, adversarial demos, or hard architectural guarantees — not just a demo that runs once. The bugs are logged, not hidden, and the scope limits are stated directly rather than implied.

**More detail**: [resume (PDF)](./Anthony_Letson_AI_Engineer_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/anthony-letson-a96241295/)
