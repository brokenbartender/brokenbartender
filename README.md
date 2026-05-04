# Cody McKenzie — @brokenbartender

**Service industry pro. DJ. AI engineer. Pontiac, MI.**

---

## The origin story

I've been behind a bar or behind a mixer most of my adult life. Running Broken Arrow Entertainment, I learned that a good DJ set lives or dies on one thing: **precision**. Not talent — precision. You feel the crowd, you calculate the transition, you match the BPM, you execute the crossfade at exactly the right bar. Every second is a prediction. Every prediction has to land.

When I started getting serious about AI a few years ago, the first thing that bothered me was hallucination. A model that confidently states the wrong thing isn't just wrong — it's a DJ that's two beats off and doesn't know it. The crowd feels it before you do. That contrast — between the brutal precision of beat-matching and the sloppy confidence of early LLMs — is what pulled me in.

I became obsessed with the gap between *what AI says it knows* and *what it actually knows*. That obsession turned into engineering.

---

## What I'm building

**[sovereign-vault](https://github.com/brokenbartender/sovereign-vault)** — Reversible PII tokenization for LLM pipelines. Send documents containing names, SSNs, and account numbers to any cloud AI for reasoning, then reconstruct the real values locally. HMAC-bound tokens, 3-layer detection (regex + GLiNER + Ollama), STRICT/LENIENT reconstruction modes. Zero required deps. 24/24 tests passing.

**Sovereign Agentic OS** *(private)* — A full multi-agent operating system: 15 MCP servers, 228 tools, 20 agent personas, and a kernel with a Gaussian resource contention field (CausalField) for multi-agent coordination. Anti-hallucination at the infrastructure level — every agent output goes through a detection pipeline before it can affect state.

**LexiProOS** *(private)* — Legal tech and digital forensics platform. Bates stamping, court filing generation, forensic document analysis, and OSINT pipelines built on the agentic OS.

---

## Stack

```
Python · FastMCP · SQLite · LanceDB · Neo4j · Tor
Claude · Gemini · Ollama (local) · HMAC-SHA256
AST analysis · probabilistic resource fields · pheromone-based IPC
```

---

## Background

I own and operate **Broken Arrow Entertainment** in Pontiac, MI — event production, DJ services, and entertainment management. Running a small business means you are simultaneously the engineer, the operator, the salesperson, and the cleanup crew. That context — building things that have to actually work in the real world, not just in a demo — shapes how I write software.

The service industry teaches you to read a room fast, handle pressure without cracking, and keep the energy up when things go sideways. Those same skills translate directly to production AI systems.

---

## Connect

- Twitter/X: [@Lexipro_Swarm](https://twitter.com/Lexipro_Swarm) — project updates
- Email: baentertainmentMI@gmail.com

---

*Currently: building privacy-first agentic infrastructure and open-sourcing the pieces that deserve to stand alone.*
