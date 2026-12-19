# Anantha Padmanabhan

**Capital markets risk-technology leader · designing and prototyping agentic AI for regulated finance**

Twenty years selling, architecting, and delivering enterprise risk platforms to tier-1 institutions (CME, Citigroup, HSBC, HKMA, SGX) — now designing and prototyping agentic systems on the Anthropic Claude API, aimed at the standard a bank's model-risk function can validate: **deterministic guardrails underneath, agents on top, a human in the loop.**

Claude Certified Architect – Foundations (https://www.credly.com/badges/07e66ac9-2cad-4f58-849b-e0efc9c55d8e/public_url)(Anthropic, 2026) · 
Claude Certified Architect - Professional (https://www.credly.com/badges/693d014f-5907-4d26-a939-772647fd2a64/public_url) (Anthropic, 2026)

---

## What's here

| Project | What it is | Where |
|---|---|---|
| **CM·RAG** | Browser-based RAG knowledge assistant for capital-markets professionals on the Anthropic API — 25-document regulatory corpus (Basel III/IV, XVA, SIMM, FRTB, SA-CCR, EMIR, ISDA netting), relevance-scored retrieval, full retrieval-trace panel | [`cm-rag`](https://github.com/ananthaP6167/cm-rag) · open source |
| **Capital Markets Reconciliation Platform** | Experimental reference design, not in production — an enterprise reconciliation platform designed and scaffolded with seven agents, each working alone: six Claude agents (break investigation, broker onboarding, pattern analysis, config review, sign-off briefings, natural-language query) and one plain-Python bootstrap agent; five MCP server scaffolds; human-in-the-loop write blocking, tool-result envelopes, hallucination-guard scaffold; multi-cloud Kubernetes deployment design | [Architecture & write-up](https://capmarkets-ai.com/reconciliation-platform.html) · code private |
| **Treasury PoC V1.5** | Forward-tested VaR architecture: an LLM reads Federal Reserve communications and emits bounded, structured regime signals into a deterministic multifractal (MMAR) volatility engine — pre-registered falsification protocol, three-lab adversarial review | [capmarkets-ai.com/treasury-poc](https://capmarkets-ai.com/treasury-poc) |
| **Quantum-Augmented Risk** | Seven-layer deep-tail risk architecture with quantum compute at the tail-sampling layer, plus a classical tensor-network measurement of whether the multifractal cascade is efficiently representable — the result reopens the loading layer as a *candidate* for quantum advantage (necessary, not sufficient; no advantage claimed) | [capmarkets-ai.com/quantum-computing](https://capmarkets-ai.com/quantum-computing) |

## Research

Three SSRN working papers on AI-driven and quantum-augmented risk:

- [Quantum-Augmented Risk Management for Capital Markets: An Architectural Perspective and Empirical Loading-Layer Measurement](https://ssrn.com/abstract=6874958) — 2026
- [Risk Intelligence — A New Era for Institutional Finance](https://ssrn.com/abstract=6615841) — 2026
- [Risk Intelligence — A New Era for Capital Markets](https://ssrn.com/abstract=6584378) — 2026

**Essays** — a practitioner reads Dario Amodei ([all essays](https://capmarkets-ai.com/essays/)):

- [*Buying Time: A Practitioner Reads Dario Amodei's "The Adolescence of Technology"*](https://capmarkets-ai.com/essays/buying-time/) — on why "diffusion merely buys time" has it backwards: buying time is what institutions are for.
- [*Deployable Trust: A Practitioner Reads Dario Amodei's "Machines of Loving Grace"*](https://capmarkets-ai.com/essays/deployable-trust/) — on why adoption moves at the speed institutions can validate what they deploy.

## How I build

Claude API · Claude Code · MCP servers · multi-agent orchestration with tool use and structured outputs · evaluation frameworks · human-in-the-loop escalation that always terminates cleanly · Python · Kubernetes · Redis · multi-cloud

**Elsewhere:** [capmarkets-ai.com](https://capmarkets-ai.com) · [LinkedIn](https://www.linkedin.com/in/anantha-padmanabhan-a015502) · [Google Scholar](https://scholar.google.com/citations?user=S67Qg4oAAAAJ)
