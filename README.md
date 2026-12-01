<p>
<a href="https://vazquezdev.pro/en">
<picture>
<source media="(min-width: 1012px)" srcset="assets/header.svg">
<source media="(min-width: 880px)" srcset="assets/header-medium.svg">
<source media="(min-width: 600px) and (max-width: 767px)" srcset="assets/header-medium.svg">
<img src="assets/header-narrow.svg" width="100%" alt="Adrián Vázquez · AI Engineer · Barcelona. AI that works in production, not just in the demo. Sole AI engineer at CSR Online · 5 systems in production. Available for roles &amp; projects.">
</picture>
</a>
</p>

I design, build and run AI systems in production: the two at [CSR Online](https://www.csr-online.net/), which I handle single-handedly, and my own products at VazquezDev. I build agents, RAG systems and MCP servers, with validated outputs, evals and human review where it matters.

[vazquezdev.pro](https://vazquezdev.pro/en) · [adrian@vazquezdev.pro](mailto:adrian@vazquezdev.pro) · CV [EN](https://vazquezdev.pro/CV_AdrianVazquez_EN.pdf)&nbsp;/&nbsp;[ES](https://vazquezdev.pro/CV_AdrianVazquez_ES.pdf)&nbsp;·&nbsp;[LinkedIn](https://www.linkedin.com/in/adrivaz/)

## Selected work

Two AI systems in production at CSR Online and three products of my own. Each has a case study: the problem, how I built it and why, and its measured&nbsp;figures.

<p>
<a href="https://vazquezdev.pro/en#trabajo">
<picture>
<source media="(min-width: 1150px)" srcset="assets/systems-wide.svg">
<img src="assets/systems.svg" alt="Systems I run: 5 systems, 5 in production. Each one's status and figure are listed below.">
</picture>
</a>
</p>

### At CSR Online

**[Private AI Gateway](https://vazquezdev.pro/en/work/private-ai-gateway)** · In production<br>
For small businesses: any request carrying personal data is answered by a model on the company's own server.<br>
`524 functional checks · 0 failures`

**[Enterprise AI Context](https://vazquezdev.pro/en/work/enterprise-ai-context)** · In production, development paused<br>
An assistant that answers questions about a company's email, documents and business data, and cites where every fact comes from.<br>
`~5,560 tests · trap suite 13/13`

### My own products

**[ReportAI](https://vazquezdev.pro/en/work/reportai)** · Live · v1.1.0<br>
A technician dictates the visit and the report comes out in the company's own Word template, sent only once they have checked it.<br>
`83 published eval cases · 0 invented values`<br>
[Demo](https://reportai.vazquezlabs.com/) · [Architecture](https://reportai.vazquezlabs.com/architecture) · [Evals](https://github.com/avaazquezz/ReportAI/blob/main/docs/evals.md) · [Code](https://github.com/avaazquezz/ReportAI)

**[Qdrant-MCP](https://vazquezdev.pro/en/work/qdrant-mcp)** · Published · v2.12<br>
An MCP server with Qdrant's full API: 58 tools, text search and a search-quality advisor.<br>
`766 tests · 98% coverage`<br>
[Docs](https://mcp-qdrant.vazquezlabs.com/) · [Code](https://github.com/avaazquezz/Qdrant-MCP) · [PyPI](https://pypi.org/project/mcp-qdrant/) · [MCP Registry](https://registry.modelcontextprotocol.io/?q=io.github.avaazquezz%2Fmcp-qdrant)

**[Spanish Laws for RAG](https://vazquezdev.pro/en/work/spanish-laws-rag)** · Live · Apify Store<br>
Spain's consolidated legislation as RAG-ready chunks, in the wording in force on any date. It syncs only what changes.<br>
`One reform: 7 upserts and 1 delete, 261 chunks untouched`<br>
[Apify Store](https://apify.com/vazquezdev/spanish-laws-rag) · [Website](https://spanish-laws.vazquezlabs.com/en) · [Code](https://github.com/avaazquezz/boe-rag-sync)

Also public: [NotaBene](https://github.com/avaazquezz/NotaBene-App), a self-hosted digital lab notebook for research teams (FastAPI, Nuxt, PostgreSQL, Redis, MinIO), and [InakaMoments](https://github.com/avaazquezz/InakaMoments), a public site and SaaS admin panel for an event-decoration business (Nuxt 4, Supabase,&nbsp;Docker).

## How I build AI for production

- **It doesn't make things up.** ReportAI: 0 invented values across 83 published eval cases.
- **Quality is measured, not assumed.** Enterprise AI Context: trap suite from 8/11 to 13/13.
- **Data leaves only when it may.** Private AI Gateway: a Spanish personal-data detector (Presidio + spaCy) before any external model.
- **A person decides what can't be undone.** Qdrant-MCP: a read-only mode, and empty filters that would wipe a collection are refused.

I write each task as a contract (scope, interfaces and the tests it must pass); AI coding agents implement it; I review every diff and let tests, strict type checks and evals decide. Nothing gets merged that I can't&nbsp;explain.

## Experience

- **AI Engineer** · CSR Online · Mar 2026 – present<br>
  Sole engineer in the AI department, reporting directly to the co-founder and CTO. I design, build and run its two AI systems in production on my own.
- **Independent AI Engineer** · VazquezDev · Oct 2025 – present<br>
  My independent lab, where ReportAI, Qdrant-MCP and Spanish Laws for RAG come from. In parallel with my full-time role at CSR Online.
- **Independent Full Stack Product Engineer** · VazquezDev · Sep 2023 – Sep 2025<br>
  6 business-management SaaS products, end to end: architecture, database, frontend, deployment and production.
- **Backend & Data Infrastructure Engineer (Internship)** · Senyum SL · Sep 2024 – Jul 2025<br>
  SQL Server administration and T-SQL tuning, C#/.NET (a3ERP) integrations, Power BI.

## Stack

The tools behind the five systems.

- **AI & models:** Claude · OpenAI · Ollama · Groq Whisper · fastembed · LangGraph · LiteLLM · Presidio ·&nbsp;spaCy
- **Data & retrieval:** PostgreSQL · pgvector · Qdrant
- **Backend:** Python · FastAPI · Pydantic · MCP SDK · httpx · xml.etree ·&nbsp;docxtpl
- **Interfaces & transport:** Nuxt · LibreChat · stdio · streamable-http
- **Infra & delivery:** Docker · Caddy · Apify SDK · Gotenberg

## Got a role or a project? Let's talk.

AI engineering roles, projects and collaborations: RAG over company data, agents, MCP integrations or LLM infrastructure that has to work in production. Based in Barcelona, open to remote work and relocation. EU citizen, no visa sponsorship required. Native Spanish and Catalan, professional working proficiency in English. Email is the fastest way to reach me.

- [adrian@vazquezdev.pro](mailto:adrian@vazquezdev.pro)
- [Cortex AI](https://brain.vazquezdev.pro): an interactive assistant over my portfolio
- Instagram: [@vazquezdev.ai](https://www.instagram.com/vazquezdev.ai/)
