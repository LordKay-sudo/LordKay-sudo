<h1 align="center">Lordwill Kandiro</h1>

<p align="center">
  Software engineer · production platforms · AI, RAG &amp; knowledge graphs · open source
</p>

<p align="center">
  <a href="https://portfolio.lordkay.com">Portfolio</a> ·
  <a href="mailto:lkandiro@gmail.com">Email</a>
</p>

---

Full-stack engineer with **about six years** shipping Spring Boot / Angular production systems, plus public work in **graph-grounded AI**, biomedical knowledge tooling, and upstream OSS (Angular, Spring Boot, Embabel).

Harare, Zimbabwe · open to remote / relocation

## Featured work

| Project | What it is |
|---------|------------|
| [**BioInsight Graph**](https://github.com/LordKay-sudo/bioinsight-graph) | Disease–target knowledge graph — Open Targets ETL → Neo4j → FastAPI → React explorer |
| [**GapForge**](https://github.com/LordKay-sudo/gapforge) | Translational gap hunter for stalled drug programs — agents propose, humans dispose (HITL) |
| [**OntoHarness**](https://github.com/LordKay-sudo/ontoharness) | Competency-question contracts for AI agents — vocab gate + SHACL before graph commits |
| [**PeerLens**](https://github.com/LordKay-sudo/peerlens) | Transparent research quality signals — Crossref/arXiv ingest, explainable checks, cited RAG Q&amp;A |
| [**embabel-mcp**](https://github.com/LordKay-sudo/embabel-mcp) | MCP server for BioInsight Graph — same API surface agents and UI share |
| [**portfolio**](https://github.com/LordKay-sudo/portfolio) | This site — [portfolio.lordkay.com](https://portfolio.lordkay.com) |

## Ecosystem

```mermaid
flowchart LR
  BI[BioInsight Graph]
  KG[kg-rag-demo]
  MCP[embabel-mcp]
  GF[GapForge]
  OH[OntoHarness]
  PL[PeerLens]
  BI --> KG
  BI --> MCP
  GF --> OH
  GF --> MCP
  OH --> BI
```

## Also building

- [**multi-agent-support-triage-api**](https://github.com/LordKay-sudo/multi-agent-support-triage-api) — FastAPI + LangGraph support triage with Pydantic contracts
- [**ai-support-copilot-api**](https://github.com/LordKay-sudo/ai-support-copilot-api) — Spring Boot + Spring AI RAG copilot
- [**bedrock-rag-agentcore-split**](https://github.com/LordKay-sudo/bedrock-rag-agentcore-split) — Bedrock Knowledge Base RAG vs AgentCore on AWS

## Open source contributions

- [**Angular**](https://github.com/angular/angular) — compiler-cli incremental rebuild crash with TypeScript 5.9 ([#69548](https://github.com/angular/angular/pull/69548))
- [**Spring Boot**](https://github.com/spring-projects/spring-boot) — Micrometer registry lifecycle on shutdown ([#50886](https://github.com/spring-projects/spring-boot/pull/50886)); metrics test defaults ([#51142](https://github.com/spring-projects/spring-boot/pull/51142))
- [**Embabel Agent**](https://github.com/embabel/embabel-agent) — streaming probe cache ([#1927](https://github.com/embabel/embabel-agent/pull/1927)); MCP Actuator health ([#1773](https://github.com/embabel/embabel-agent/pull/1773))
- [**Embabel DICE**](https://github.com/embabel/dice) — knowledge-graph construction, provenance, chunk lifecycle ([#33](https://github.com/embabel/dice/pull/33), [#51](https://github.com/embabel/dice/issues/51))
- [**Spring Data JPA**](https://github.com/spring-projects/spring-data-jpa) — AOT repository generation ([#4290](https://github.com/spring-projects/spring-data-jpa/issues/4290)); EntityGraph repro ([#4284](https://github.com/spring-projects/spring-data-jpa/issues/4284))

## Stack

`Java` · `Spring Boot` · `Python` · `FastAPI` · `TypeScript` · `Angular` · `React` · `Neo4j` · `PostgreSQL` · `AWS Bedrock` · `LangGraph` · `RAG` · `Docker`

---

<p align="center"><sub>Demo/research tooling only — not clinical or regulatory-grade unless stated in each repo.</sub></p>
