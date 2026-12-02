# Santu Felli

HEC Paris student (Grande École, M1). I build AI systems that have to hold up in the real world: agents that face clients, planners that face hard constraints, pipelines that run overnight without me. I like problems where the model is only one part and the rest is engineering: guardrails, evaluation, measurement.

## Projects

### [Levante](https://github.com/NexxoSantu/levante) · client-facing AI agent
An agent that sits next to a commercial proposal: the client asks questions alone, gets answers that cite the slides, and change requests reach the team after one click. The model never writes a price (code does) and every answer passes deterministic output rails; read-only MCP tools, retrieval and a kernel-level sandbox (NVIDIA OpenShell) are in progress ahead of a client pilot in January 2027.
**300-case evaluation: 0 invented numbers, 0 leaks, 0 commitments; 53/53 change requests caught; $0.017 per question.**
`TypeScript` `Python` `Claude` `MCP` `RAG` `NVIDIA OpenShell`

### Drone-fleet mission planner · European Defence Tech Hackathon, Paris, Nov 2026
Challenge set by Alta Ares, with Gabriel Concordel. Assign a mixed fleet of scout and strike drones to ground contacts in under a minute, under ten hard rules (no-fly zones, separation, battery, time windows). Target selection with a scarcity price, exact trajectory checks, large-neighbourhood search, and a policy for when the radio link is cut.
**23,542 points vs 12,308 for the official baseline; 1.9× on 80 sealed scenarios, 2.8× on the largest fleets; zero rejected plans.**
`Python` `optimisation` `local search`

### [mini-language-model](https://github.com/NexxoSantu/mini-language-model) · Hi!ckathon 2026, HEC Paris
Emotion prediction (valence, arousal) on parliamentary speeches in several languages, with no labelled training data. We trained a small encoder-only Transformer from scratch (own BPE tokenizer, masked-language-model pre-training) and treated each leaderboard submission as a measurement to calibrate without labels.
**0.74 CCC on arousal (4th on the live leaderboard; the leader at 0.78).**
`PyTorch` `Transformers from scratch` `evaluation`

### [Overnight prospecting engine](https://github.com/NexxoSantu/prospecting-engine) · in production
For HEC Junior Conseil's members: one sentence in the evening, a reviewed kit of personalised emails the next morning. A Python conductor with narrow model roles (writer, judge, separate verifier), a 180-day contact rule checked before any contact data is bought, and fallback to neighbouring niches without asking.
**Kits of 600 to 1,000 emails per member; a 407-email wave with zero failures; 700+ tests.**
`Python` `SQLite` `Claude` `agents`

## How I work

I set the objective, the rules and the test protocol, then build with AI coding agents and judge every change by measurement, not by impression: held-out or sealed test sets, offline re-judging, blocking criteria that must stay at zero.

## Also

Treasurer and business developer at HEC Junior Conseil (studies for companies, from scoping to signed proposal). Earlier: Human.IA (synthetic populations for social simulation, with Maxime Conti) and CloserAI (real-time sales copilot), both paused.

`Python` · `TypeScript` · `PyTorch` · `LLM agents and evals` · `MCP` · `optimisation`
