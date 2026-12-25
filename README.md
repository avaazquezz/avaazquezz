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

I listen to what a company needs, get to the bottom of the problem and build the AI that solves it in production. I'm the sole AI engineer at [CSR Online](https://www.csr-online.net/), where I own the two large AI projects end to end, and I run my own products at VazquezDev. Mostly agents, RAG systems and MCP servers, with validated outputs, evals and human review where it&nbsp;matters.

[vazquezdev.pro](https://vazquezdev.pro/en) · [adrian@vazquezdev.pro](mailto:adrian@vazquezdev.pro) · CV [EN](https://vazquezdev.pro/CV_AdrianVazquez_EN.pdf)&nbsp;/&nbsp;[ES](https://vazquezdev.pro/CV_AdrianVazquez_ES.pdf)&nbsp;·&nbsp;[LinkedIn](https://www.linkedin.com/in/adrivaz/)

## Selected work

Three products of my own, all live. Each has a case study: the problem, how I built it and why, and its measured&nbsp;figures.

<p>
<a href="https://vazquezdev.pro/en#trabajo">
<picture>
<source media="(min-width: 1150px)" srcset="assets/systems-wide.svg">
<img src="assets/systems.svg" alt="My own products: 3, all live. Each one's status and figure are listed below.">
</picture>
</a>
</p>

**[ReportAI](https://vazquezdev.pro/en/work/reportai)** · Live · v1.1.0<br>
Field technicians take notes on site, often with no signal, and write the report up afterwards. With ReportAI they dictate the visit and the report comes out in the company's own Word template, sent only once they have checked it.<br>
`83 published eval cases · 0 invented values`<br>
[Demo](https://reportai.vazquezlabs.com/) · [Architecture](https://reportai.vazquezlabs.com/architecture) · [Evals](https://github.com/avaazquezz/ReportAI/blob/main/docs/evals.md) · [Code](https://github.com/avaazquezz/ReportAI)

**[Qdrant-MCP](https://vazquezdev.pro/en/work/qdrant-mcp)** · Published · v2.12<br>
Qdrant's official MCP server has two tools, store and find. This one gives Claude, and any MCP client, the full API: 58 tools, text search and a search-quality advisor.<br>
`766 tests · 98% coverage`<br>
[Docs](https://mcp-qdrant.vazquezlabs.com/) · [Code](https://github.com/avaazquezz/Qdrant-MCP) · [PyPI](https://pypi.org/project/mcp-qdrant/) · [MCP Registry](https://registry.modelcontextprotocol.io/?q=io.github.avaazquezz%2Fmcp-qdrant)

**[Spanish Laws for RAG](https://vazquezdev.pro/en/work/spanish-laws-rag)** · Live · Apify Store<br>
Spain's official legal data holds every version of every article, and the latest isn't always the one in force. This Actor returns RAG-ready chunks in the wording in force on any date, and syncs only what changes.<br>
`One reform: 19 chunks updated, 258 untouched`<br>
[Apify Store](https://apify.com/vazquezdev/spanish-laws-rag) · [Website](https://spanish-laws.vazquezlabs.com/en) · [Code](https://github.com/avaazquezz/boe-rag-sync)

Also public: [NotaBene](https://github.com/avaazquezz/NotaBene-App), a self-hosted digital lab notebook for research teams (FastAPI, Nuxt, PostgreSQL, Redis, MinIO), and [InakaMoments](https://github.com/avaazquezz/InakaMoments), a public site and SaaS admin panel for an event-decoration business (Nuxt 4, Supabase,&nbsp;Docker).

## How I work

I start by listening: what the company does, what the problem is and what it needs. I write it down and build from there. My base is full stack and I build every layer myself, from the interface to the servers, so the person who heard the problem is the one who solves&nbsp;it.

Whatever I build, four rules hold:

- **It doesn't make things up.** ReportAI: 0 invented values across 83 published eval cases.
- **Quality is measured, not assumed.** Qdrant-MCP: 766 tests, 98% coverage, and a tool that measures a collection's recall and latency.
- **It survives a failure halfway.** Spanish Laws for RAG: it delivers, records, then charges, so an interrupted run never bills anyone twice.
- **A person decides what can't be undone.** Qdrant-MCP: a read-only mode, and empty filters that would wipe a collection are refused.

I write each task as a contract (scope, interfaces and the tests it must pass); AI coding agents implement it; I review every diff and let tests, strict type checks and evals decide. Nothing gets merged that I can't&nbsp;explain.

## Experience

- **AI Engineer** · CSR Online · Mar 2026 – present<br>
  Sole engineer in the AI department, reporting directly to the co-founder and CTO. I own the company's two large AI projects end to end, on my own, both in production, and I also build many automations and other AI and software projects.
- **Independent AI Engineer** · VazquezDev · Oct 2025 – present<br>
  My independent lab, where ReportAI, Qdrant-MCP and Spanish Laws for RAG come from. In parallel with my full-time role at CSR Online.
- **Independent Full Stack Product Engineer** · VazquezDev · Sep 2023 – Sep 2025<br>
  6 business-management SaaS products, end to end: architecture, database, frontend, deployment and production.
- **Backend & Data Infrastructure Engineer (Internship)** · Senyum SL · Sep 2024 – Jul 2025<br>
  SQL Server administration and T-SQL tuning, C#/.NET (a3ERP) integrations, Power BI.

## Stack

The tools behind the three products.

- **AI & models:** Claude · OpenAI · Groq Whisper · fastembed ·&nbsp;LangGraph
- **Data & retrieval:** PostgreSQL · Qdrant
- **Backend:** Python · FastAPI · Pydantic · MCP SDK · httpx · xml.etree ·&nbsp;docxtpl
- **Interfaces & transport:** Nuxt · stdio · streamable-http
- **Infra & delivery:** Docker · Caddy · Apify SDK · Gotenberg

## Got a role or a project? Let's talk.

Tell me what the role is, or what problem you want solved. I'm open to AI engineering roles, projects and collaborations: RAG over company data, agents, MCP integrations or LLM infrastructure that has to work in production. Based in Barcelona, open to remote work and relocation. EU citizen, no visa sponsorship required. Native Spanish and Catalan, professional working proficiency in English. Email is the fastest way to reach me.

- [adrian@vazquezdev.pro](mailto:adrian@vazquezdev.pro)
- [Cortex AI](https://brain.vazquezdev.pro): an interactive assistant over my portfolio
- Instagram: [@vazquezdev.ai](https://www.instagram.com/vazquezdev.ai/)
