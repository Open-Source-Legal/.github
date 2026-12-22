# Open Source Legal

**Open-source infrastructure for legal AI.**

Parsing, Word redlining, structured extraction, and a document backend with a built-in MCP server. Each project works on its own, and they are built to fit together.

---

Every legal AI product needs the same things underneath it. Documents have to be parsed into text that keeps its layout. They have to be stored, permissioned and searched. Structured data has to come out of them with a pointer back to the source. Word files have to come back with real tracked changes.

That work is hard to get right and it is the same for everyone. We build it in the open so you can spend your time on the part that is yours.

### The stack

```
YOUR PRODUCT    Review tools, drafting tools, agents, internal workflows
     ↑
DISPLAY         react-contract-annotate · react-docxodus-viewer · CAML · OS-Legal-Style
BACKEND         OpenContracts: store, permission, annotate, search, cite (GraphQL · REST · MCP)
EXTRACT         Tabula Razer
WORD            Docxodus · Python-Redlines
PARSE           Doc Chipper · Warp-Ingest · docxodus-service · privacy-filter
DATA MODEL      contract-data-model · PlasmaPDF
```

### Projects

| Layer | Project | What it does | License |
|-------|---------|--------------|---------|
| Backend | **[OpenContracts](https://github.com/Open-Source-Legal/OpenContracts)** | The document backend for legal AI: ingestion, annotation, permissions, a citation graph and agents behind GraphQL, REST and MCP. Self-hosted. | MIT |
| Word | **[Docxodus](https://github.com/JSv4/Docxodus)** | The Word engine: render, edit, diff and redline `.docx` with native tracked changes. Runs in .NET, in the browser through WebAssembly, from Python and as an MCP server. | MIT |
| Word | **[Python-Redlines](https://github.com/JSv4/Python-Redlines)** | Native Word tracked-change redlines from Python, with no Microsoft Word dependency. | MIT |
| Parse | **[Doc Chipper](https://github.com/Open-Source-Legal/doc-chipper)** | Stateless document parsing: PDF, DOCX, TXT and Markdown in; text, token layout and structure out. | MIT |
| Parse | **[Warp-Ingest](https://github.com/Open-Source-Legal/Warp-Ingest)** | Deterministic, rule-based PDF parser: layout, structure and hierarchy with no GPU. | Apache-2.0 |
| Parse | **[docxodus-service](https://github.com/Open-Source-Legal/docxodus-service)** | DOCX parsing microservice: text, structure and character-offset annotations. | AGPL-3.0 |
| Parse | **[privacy-filter](https://github.com/Open-Source-Legal/privacy-filter)** | PII detection microservice: plain text in, detection spans out. | MIT |
| Extract | **[Tabula Razer](https://github.com/Open-Source-Legal/tabula-razer)** | Structured extraction: run a fieldset across a corpus and get grounded JSONL per field. | MIT |
| Data model | **[contract-data-model](https://github.com/Open-Source-Legal/contract-data-model)** | The shared data model: token layers, annotations and relationships as Python types and JSON Schema. | MIT |
| Data model | **[PlasmaPDF](https://github.com/JSv4/PlasmaPDF)** | Converts between text spans and positioned PDF tokens, so a model's answer can be drawn on the page. | MIT |
| Display | **[react-contract-annotate](https://github.com/Open-Source-Legal/react-contract-annotate)** | Control-free React viewer and annotator for PDF and DOCX. | MIT |
| Display | **[react-docxodus-viewer](https://github.com/JSv4/react-docxodus-viewer)** | React component for viewing and comparing DOCX in the browser. | MIT |
| Display | **[CAML](https://github.com/Open-Source-Legal/caml)** | Corpus Article Markup Language: a markdown superset for legal articles and knowledge bases. | MIT |
| Display | **[OS-Legal-Style](https://github.com/Open-Source-Legal/OS-Legal-Style)** | React component library and design system shared by the projects above. | MIT |
| Content | **[authority-packs](https://github.com/Open-Source-Legal/authority-packs)** | Curated bodies of law and citation taxonomies for OpenContracts citation enrichment. | CC BY-SA 4.0 |

### Start here

- **Try it in the browser.** [redlines.opensource.legal](https://redlines.opensource.legal) compares two Word files into tracked changes. The files never leave your browser.
- **Give an agent tracked changes.** [A twenty-line recipe](https://opensource.legal/articles/give-an-agent-word-tracked-changes) wraps the redline engine in an MCP tool.
- **Run the backend.** [OpenContracts](https://github.com/Open-Source-Legal/OpenContracts#quick-start) starts with Docker Compose and exposes every corpus over MCP.

### The conviction

Software is a necessary but not sufficient condition for innovation in the governance layer of our societies. The real value lives in human expertise, judgment, and preference: the people who understand what a clause means, why a regulation matters, and how a policy should evolve. No amount of tooling replaces that.

The open source legal stack exists to free you from the software problem. Stop rebuilding document parsers. Stop licensing comparison engines. Stop fighting your infrastructure. The plumbing should be solved, shared, and invisible, so that every hour of human attention goes toward the work that only humans can do.

---

<sub>**[opensource.legal](https://opensource.legal)** · Built in the open by the Open Source Legal community.</sub>
