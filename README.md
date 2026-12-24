<h1 align="center">Lordwill Kandiro</h1>

<p align="center">
  Software engineer. Production platforms, knowledge graphs, and open source.
</p>

<p align="center">
  <a href="https://portfolio.lordkay.com"><img src="https://img.shields.io/badge/Portfolio-portfolio.lordkay.com-24292f?style=flat-square" alt="Portfolio" /></a>
  <a href="mailto:lkandiro@gmail.com"><img src="https://img.shields.io/badge/Email-lkandiro%40gmail.com-24292f?style=flat-square" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Harare-Zimbabwe-24292f?style=flat-square" alt="Harare, Zimbabwe" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-24292f?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring%20Boot-24292f?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Angular-24292f?style=flat-square&logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/Python-24292f?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Neo4j-24292f?style=flat-square&logo=neo4j&logoColor=white" alt="Neo4j" />
</p>

---

Full-stack engineer with over six years building Spring Boot and Angular systems for production use. I also publish tools for knowledge graphs, paper search, and biomedical data, and I contribute fixes to Angular, Spring Boot, and Embabel.

## Featured work

| Project | What it is |
|---------|------------|
| [BioInsight Graph](https://github.com/LordKay-sudo/bioinsight-graph) | Disease and target data from Open Targets, stored in Neo4j, served by FastAPI, and browsed in React |
| [GapForge](https://github.com/LordKay-sudo/gapforge) | Notes on why a drug program stalled, with a person reviewing each hypothesis before it is kept |
| [OntoHarness](https://github.com/LordKay-sudo/ontoharness) | Checks proposed graph changes against a vocabulary and SHACL shapes before they are saved |
| [PeerLens](https://github.com/LordKay-sudo/peerlens) | Pulls Crossref and arXiv metadata, runs explainable checks, and answers questions with citations |
| [embabel-mcp](https://github.com/LordKay-sudo/embabel-mcp) | MCP server so agents can call the same BioInsight Graph API the web app uses |
| [portfolio](https://github.com/LordKay-sudo/portfolio) | Source for [portfolio.lordkay.com](https://portfolio.lordkay.com) |

## How the projects connect

- [BioInsight Graph](https://github.com/LordKay-sudo/bioinsight-graph) is the main graph. [kg-rag-demo](https://github.com/LordKay-sudo/kg-rag-demo) adds cited document search, and [embabel-mcp](https://github.com/LordKay-sudo/embabel-mcp) exposes the same API to agents.
- [GapForge](https://github.com/LordKay-sudo/gapforge) uses [OntoHarness](https://github.com/LordKay-sudo/ontoharness) to check proposed graph changes, and embabel-mcp for agent access.
- OntoHarness can also sit in front of BioInsight Graph before a change is saved.
- [PeerLens](https://github.com/LordKay-sudo/peerlens) is the paper-quality side of the same research tooling.

## Also building

- [multi-agent-support-triage-api](https://github.com/LordKay-sudo/multi-agent-support-triage-api): FastAPI and LangGraph support triage with Pydantic contracts
- [ai-support-copilot-api](https://github.com/LordKay-sudo/ai-support-copilot-api): Spring Boot and Spring AI RAG copilot
- [bedrock-rag-agentcore-split](https://github.com/LordKay-sudo/bedrock-rag-agentcore-split): Bedrock Knowledge Base RAG compared with AgentCore on AWS

## Open source contributions

- [Angular](https://github.com/angular/angular): compiler-cli incremental rebuild crash with TypeScript 5.9 ([#69548](https://github.com/angular/angular/pull/69548))
- [Spring Boot](https://github.com/spring-projects/spring-boot): Micrometer registry lifecycle on shutdown ([#50886](https://github.com/spring-projects/spring-boot/pull/50886)); metrics test defaults ([#51142](https://github.com/spring-projects/spring-boot/pull/51142))
- [Embabel Agent](https://github.com/embabel/embabel-agent): streaming probe cache ([#1927](https://github.com/embabel/embabel-agent/pull/1927)); MCP Actuator health ([#1773](https://github.com/embabel/embabel-agent/pull/1773))
- [Embabel DICE](https://github.com/embabel/dice): knowledge-graph construction, provenance, chunk lifecycle ([#33](https://github.com/embabel/dice/pull/33), [#51](https://github.com/embabel/dice/issues/51))
- [Spring Data JPA](https://github.com/spring-projects/spring-data-jpa): AOT repository generation ([#4290](https://github.com/spring-projects/spring-data-jpa/issues/4290)); EntityGraph repro ([#4284](https://github.com/spring-projects/spring-data-jpa/issues/4284))

## Stack

Java, Spring Boot, Python, FastAPI, TypeScript, Angular, React, Neo4j, PostgreSQL, AWS Bedrock, LangGraph, RAG, Docker

---

<p align="center"><sub>These are demo and research tools. They are not clinical or regulatory-grade unless a repo says otherwise.</sub></p>
