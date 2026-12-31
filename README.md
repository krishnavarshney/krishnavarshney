<!-- Banner, typing line, stack icons and badges are static files in ./assets, so they load fast and can't go down.
     Stat cards are rebuilt daily into ./profile by .github/workflows/readme-cards.yml.
     The snake is rebuilt twice a day into the `output` branch by .github/workflows/snake.yaml. -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="Krishna Kanhaiya Varshney, AI Systems Engineer: insurance intelligence, LLM + RAG systems, pricing and portfolio analytics, decision platforms">
</picture>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/typing-dark.svg">
    <img src="./assets/typing-light.svg" width="640" alt="Building production AI for insurance. LLM + RAG knowledge systems. Rule, pricing and resolution engines. Analytics that explain what changed.">
  </picture>
</p>

<p align="center">
  <a href="https://linkedin.com/in/krishnav123"><img src="./assets/badges/linkedin.svg" height="30" alt="LinkedIn"></a>
  <a href="https://kkvarshney.streamlit.app"><img src="./assets/badges/portfolio.svg" height="30" alt="Portfolio"></a>
  <a href="https://kaggle.com/krishvarshney"><img src="./assets/badges/kaggle.svg" height="30" alt="Kaggle"></a>
  <a href="mailto:krishnavarshney@outlook.com"><img src="./assets/badges/email.svg" height="30" alt="Email"></a>
</p>

## About me

I'm an AI systems engineer working where insurance, data and software meet. My work usually starts with data an insurance team can't use as it is: vendor feeds that spell one car model three ways, pricing rules buried inside core systems, policy knowledge nobody can search. It ends with a tool that shows its reasoning, like a resolution engine that attaches a confidence score and a pricing-safe flag, a rule engine underwriters change without a release, or an assistant that answers from the documents it was given.

In my own time I build AI and developer tools in the open. [SmartReq](https://github.com/krishnavarshney/SmartReq) launched on Product Hunt in December 2026.

- **Insurance AI:** motor pricing data, make-model-variant resolution, IDV underwriting workflows, RAG over insurance knowledge
- **Pricing and portfolio analytics:** cohort and GLM-style pipelines, premium computation, dashboards that explain what changed
- **AI products:** multi-model workspaces, retrieval with citations, local models through Ollama
- **Engineering:** TypeScript and Python end to end, typed APIs, tests and CI, audit trails by default

**How I build**

1. **Start from the decision** the tool has to support, not from the model.
2. **Make the pipeline reproducible** before making it clever.
3. **Build validation and audit in** from day one.
4. **Beat an interpretable baseline** before reaching for anything heavier.
5. **Ship an interface people use**, then add monitoring.

## Featured work

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/krishnavarshney/SmartReq"><img src="./assets/projects/smartreq-demo.gif" width="100%" alt="SmartReq demo: a request returns 200 OK, a bulk run of 12 requests flags failures, and the CLI runs the same tests"></a>

### [SmartReq](https://github.com/krishnavarshney/SmartReq)

An API client that runs in your browser, keeps your collections in Git and runs the same tests in CI. No account and no sync server.

- Data-driven runs from CSV or JSON, up to 50 in parallel
- Multi-step flows, OpenAPI contract checks, fuzzing and a mock server built in
- `npx smartreq run` replays the same tests in CI with JUnit reports

`TypeScript` `React 19` `Node CLI` `PWA`

[Open the app](https://smart-req.vercel.app) · [npm](https://www.npmjs.com/package/smartreq) · [Repo](https://github.com/krishnavarshney/SmartReq)

<a href="https://www.producthunt.com/products/smartreq?utm_source=badge-featured&utm_medium=badge&utm_campaign=badge-smartreq"><img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1385881&theme=neutral" width="200" alt="SmartReq on Product Hunt"></a>

</td>
<td width="50%" valign="top">

<a href="https://github.com/krishnavarshney/Nexus-AI"><img src="./assets/projects/nexus-ai.jpg" width="100%" alt="Nexus AI building an interactive dashboard, rendered live next to the chat"></a>

### [Nexus AI](https://github.com/krishnavarshney/Nexus-AI)

A multi-model AI workspace where the conversation is the workspace: the model builds live pages, charts your data, reads your files and runs Python.

- Gemini, OpenAI, Anthropic, OpenRouter and local Ollama in one thread
- Knowledge base with inline citations down to the PDF page
- Python in the browser through Pyodide, MCP tools, no-code workflows

`TypeScript` `React 19` `Express 5` `Tailwind 4`

[Website](https://krishnavarshney.github.io/Nexus-AI/) · [Repo](https://github.com/krishnavarshney/Nexus-AI)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/krishnavarshney/Pivotal-Pro-AI"><img src="./assets/projects/pivotal-pro-ai.jpg" width="100%" alt="Pivotal Pro AI: a page of charts generated from an uploaded spreadsheet"></a>

### [Pivotal Pro AI](https://github.com/krishnavarshney/Pivotal-Pro-AI)

Your spreadsheet, explained. Upload a file, get a page of charts, and see what changed and where.

- Finds big changes, unusual values and which group drove a total
- 15 chart types, pivots, joins, forecasts and regression
- The browser does the maths: 100,000 rows pivot in about 0.1 seconds

`TypeScript` `React 19` `NestJS 11` `PostgreSQL`

[Website](https://krishnavarshney.github.io/Pivotal-Pro-AI/) · [Repo](https://github.com/krishnavarshney/Pivotal-Pro-AI)

</td>
<td width="50%" valign="top">

<img src="./assets/projects/regiq.svg" width="100%" alt="RegIQ: vehicle registration data resolved to a clean, pricing-safe make, model and variant master">

### RegIQ <sub>private</sub>

The operator layer between vehicle-registration vendor feeds and a motor pricing pipeline. It turns free-text make, model, variant and fuel strings into one canonical master entry.

- Bulk ingestion of up to 1,00,000 registration numbers, resumable jobs
- Resolution engine: normalize, override, exact and fuzzy match, confidence gate
- Learns from every admin correction; customer API with per-key field mapping

`Next.js 16` `TypeScript` `FastAPI` `Prisma`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="./assets/projects/motormate.svg" width="100%" alt="MotorMate AI: question, embed, retrieve, rerank, answer">

### MotorMate AI <sub>private</sub>

A conversational assistant for motor insurance knowledge, built on retrieval over a private knowledge hub.

- Semantic search with LlamaIndex and ChromaDB
- Private embeddings through local Ollama models
- Cross-encoder reranking, admin roles and usage analytics

`Python` `Flask` `LlamaIndex` `ChromaDB` `Ollama`

</td>
<td width="50%" valign="top">

<img src="./assets/projects/premium.svg" width="100%" alt="Premium Computation Engine: masters, rules, test, audit, compute API">

### Premium Computation Engine <sub>private</sub>

A central, transparent rule engine that moves underwriting and pricing logic out of core IT systems, so business users can manage, test and deploy rules without a developer.

- Rating masters and versioned rulesets behind one compute API
- Every quote carries its audit trail
- OpenAPI contract and schema-validated payloads

`TypeScript` `React` `Vite` `OpenAPI`

</td>
</tr>
</table>

### More projects

| Project | What it does | Built with |
|---|---|---|
| **MarketXPert** <sub>private</sub> | Ranks NSE F&O stocks by how far and how cleanly they moved today, with order blocks, VWAP and opening range on each chart. Backtests run against costs and random-entry controls. | FastAPI · Next.js 16 |
| **Motor IDV Deviation Workflow** <sub>private</sub> | Scheduled browser automation and an underwriting console for IDV deviation referrals: extracts the vehicle, looks up market value, applies deterministic rules and routes cases for human review. | Next.js · Supabase · Playwright |
| [**Next.js Auth + MySQL CRUD**](https://github.com/krishnavarshney/NextJs-Auth-Mysql-CRUD) | Registration, login and session handling with a user dashboard to view, edit and delete users. | Next.js · MySQL |
| [**Streamlit portfolio**](https://github.com/krishnavarshney/st_portfolio) | The portfolio site with my live apps and demos. | Python · Streamlit |
| **Data science notebooks** | EDA, feature engineering and models on [flight prices](https://github.com/krishnavarshney/Flight-Price-Prediction), [IPL matches](https://github.com/krishnavarshney/IPL-Data-Analysis), [Olympics history](https://github.com/krishnavarshney/Olympics-history-data) and [sales data](https://github.com/krishnavarshney/Sample-sales-data). | pandas · scikit-learn |

## Tech stack

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-core-dark.svg">
    <img src="./assets/stack-core-light.svg" height="116" alt="Python, TypeScript, React, Next.js, Node.js, NestJS, FastAPI, PostgreSQL, MySQL, Prisma, Docker, Vercel, Tailwind CSS, GitHub Actions">
  </picture>
</p>

**Data and AI**

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-data-dark.svg">
    <img src="./assets/stack-data-light.svg" height="52" alt="PyTorch, scikit-learn, pandas, NumPy, Jupyter, Streamlit, Ollama">
  </picture>
</p>

Also: LlamaIndex, ChromaDB, Playwright, Vercel AI SDK.

## GitHub activity

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/stats-dark.svg">
    <img src="./profile/stats-light.svg" height="170" alt="GitHub stats">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/top-langs-dark.svg">
    <img src="./profile/top-langs-light.svg" height="170" alt="Top languages">
  </picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/krishnavarshney/krishnavarshney/output/github-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/krishnavarshney/krishnavarshney/output/github-snake.svg" width="100%" alt="Contribution graph being eaten by a snake">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
  <img src="./assets/footer-light.svg" width="100%" alt="">
</picture>
