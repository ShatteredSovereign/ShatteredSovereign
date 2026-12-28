<p align="center">
  <a href="https://infinitesystems.org">
    <img src="./assets/infinite-systems-banner.svg" alt="Infinite Systems LLC - Sovereign Suite" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://infinitesystems.org">Website</a> &middot;
  <a href="https://infinitesystems.org/suite">Sovereign Suite</a> &middot;
  <a href="https://infinitesystems.org/products">Products</a> &middot;
  <a href="https://infinitesystems.org/pricing">Pricing</a> &middot;
  <a href="https://infinitesystems.org/demo">Demo</a> &middot;
  <a href="https://infinitesystems.org/services">Services</a> &middot;
  <a href="https://infinitesystems.org/community">Community</a>
</p>

# Tyler Tolbert

**AI-native system architect · Accountant · Founder, Infinite Systems LLC**

I design privacy-first AI systems and apply public-accounting judgment to how they're built and controlled. Based in Lake Charles, Louisiana.

Architect & Founder at Infinite Systems, LLC (Feb 2026–present), where I direct the AI-assisted build of a local, privacy-first AI system that keeps its data on the machine it runs on. Previously Staff Accountant at Childress & Castille, CPAs (Nov 2021–Feb 2026). U.S. Army Combat Medic (68W), 2012–2015. B.S. Accounting, McNeese State University, 2020.

## Sovereign Suite (Source-Available Commercial Software)

Sovereign Suite is commercial software from [Infinite Systems LLC](https://infinitesystems.org). Its source is public so anyone can audit the code and verify the math, and for non-commercial evaluation. Production or commercial use requires the official Sovereign Suite desktop installer and a license from [infinitesystems.org](https://infinitesystems.org). These repositories are licensed under the Infinite Systems Source-Available License 1.0, not MIT.

- [sovereign-rag](https://github.com/ShatteredSovereign/sovereign-rag): deterministic local-first RAG index, knowledge graph, and conformance suite in TypeScript and Python.
- [sovereign-tax-export](https://github.com/ShatteredSovereign/sovereign-tax-export): zero-dependency TypeScript US tax-prep export adapters (.txf v042, UltraTax CSV/XLSX, CCH, Lacerte, Drake, Form 8949) for TaxSummaryJson v1.0, Grok Build, and Node.js.
- [sovereign-accounting](https://github.com/ShatteredSovereign/sovereign-accounting): local-first double-entry bookkeeping CLI where agents propose, code checks, and only people sign.
- [sovereign-tax-prep](https://github.com/ShatteredSovereign/sovereign-tax-prep): zero-dependency TypeScript US federal (1040, 1120-S, 1065, 1120) and 50-state tax preparation engine with IRS MeF XML, Form 8879 e-sign, Client and Accountant copies, CLI, and Web UI.
- [sovereign-payroll](https://github.com/ShatteredSovereign/sovereign-payroll): zero-dependency US payroll engine for 2024-2026 federal, 50-state and DC withholding, with EFW2, ICESA, NACHA, LaTAP and EFTPS packets and remittance GL reconciliation.
- [sovereign-workpapers](https://github.com/ShatteredSovereign/sovereign-workpapers): CPA workpapers engine for construction WIP (ASC 606 / IRC §460), oil and gas DOI, LOS, JIB and depletion, ERP-agnostic tick-and-tie reconciliation, AES-256-GCM encrypted client drops, and ACL-gated intake routing.
- [sovereign-fixed-assets](https://github.com/ShatteredSovereign/sovereign-fixed-assets): deterministic multi-book fixed-asset and IRS MACRS depreciation engine covering Form 4562, Form 4797, Section 179, bonus depreciation and §1031, as a standalone CLI and Web UI or bolted into sovereign-accounting.
- [sovereign-time-billing](https://github.com/ShatteredSovereign/sovereign-time-billing): CPA time, WIP, billing, retainer and trust (IOLTA), and accounts receivable engine, standalone or bolted into sovereign-accounting.
- [sovereign-tax-research](https://github.com/ShatteredSovereign/sovereign-tax-research): CPA primary-authority tax research engine with deterministic citation verification, client-pinned bookmarks, and per-partner playbooks.
- [sovereign-eforms](https://github.com/ShatteredSovereign/sovereign-eforms): 1099, 1098, W-2/W-3 and W-9/TIN information returns engine with IRS IRIS XML and SSA EFW2 output, standalone or bolted into sovereign-accounting.
- [sovereign-sales-tax](https://github.com/ShatteredSovereign/sovereign-sales-tax): local-first multi-state and Louisiana parish sales and use tax engine for Sovereign Suite.

## Open-Source Developer Utilities (MIT)

Free developer tools, published on npm under the MIT license.

- [Sovereign MCP Auditor](https://github.com/ShatteredSovereign/sovereign-mcp-auditor) ([npm](https://www.npmjs.com/package/sovereign-mcp-auditor)): a free, open-source VS Code and Grok Build extension that logs MCP traffic, shows latency and errors per server, and pattern-scans local MCP server source. Its read-only command-line scan also reads the MCP configs of Claude Desktop, Claude Code, Windsurf, Devin, OpenClaw and Hermes Agent.
- [sovereign-llm-stream-parsers](https://github.com/ShatteredSovereign/sovereign-llm-stream-parsers) ([npm](https://www.npmjs.com/package/sovereign-llm-stream-parsers)): dependency-free TypeScript SSE stream parsers and tool-call accumulators for OpenAI Chat Completions, OpenAI and xAI Responses API, Anthropic Messages, and native Google Gemini.
- [sovereign-ooxml-text-extract](https://github.com/ShatteredSovereign/sovereign-ooxml-text-extract) ([npm](https://www.npmjs.com/package/sovereign-ooxml-text-extract)): dependency-free text extraction from .docx, .xlsx and .pptx files in Node.js, with size and entry-count limits against zip bombs.
- [sovereign-repo-guardrails](https://github.com/ShatteredSovereign/sovereign-repo-guardrails) ([npm](https://www.npmjs.com/package/sovereign-repo-guardrails)): small command-line checks that keep a repository honest: secret scan, dead exports, dependency audit, and code-smell ratchets.
- [sovereign-pdf-extract](https://github.com/ShatteredSovereign/sovereign-pdf-extract) ([npm](https://www.npmjs.com/package/sovereign-pdf-extract)): local-first PDF and offline OCR text extraction with review flags, bounding-box citations and sandboxing of hostile PDFs.
- [sovereign-repo-standard](https://github.com/ShatteredSovereign/sovereign-repo-standard) ([npm](https://www.npmjs.com/package/sovereign-repo-standard)): dependency-free CLI and library that audits and scaffolds repositories against a senior-grade open-source release standard.
- [sovereign-file-intake](https://github.com/ShatteredSovereign/sovereign-file-intake) ([npm](https://www.npmjs.com/package/sovereign-file-intake)): dependency-free file intake router with magic-byte sniffing, container inspection, safe text decoding, and mismatch or polyglot detection for Node.js.
- [sovereign-legacy-office-extract](https://github.com/ShatteredSovereign/sovereign-legacy-office-extract) ([npm](https://www.npmjs.com/package/sovereign-legacy-office-extract)): dependency-free hardened text extractor for legacy Office (.doc, .xls, .ppt), RTF, and OpenDocument (.odt, .ods, .odp) files in Node.js.
- [sovereign-model-router](https://github.com/ShatteredSovereign/sovereign-model-router) ([npm](https://www.npmjs.com/package/sovereign-model-router)): zero-dependency TypeScript LLM model router with deterministic complexity scoring, local-only privacy enforcement, and verify-then-escalate execution for Grok Build and Node.js.
- [sovereign-pdf-to-xlsx](https://github.com/ShatteredSovereign/sovereign-pdf-to-xlsx) ([npm](https://www.npmjs.com/package/sovereign-pdf-to-xlsx)): zero-dependency TypeScript financial table harness with deterministic sanitization, math verification, airgapped BYOK or local escalation, and pure-TS .xlsx output for Grok Build and Node.js.

## Links

- [Infinite Systems LLC](https://infinitesystems.org)
- [Link hub](https://shatteredsovereign.github.io/tylertolbert-links/)
- [X (@TylerGTolbert)](https://x.com/TylerGTolbert)
- [Threads (@tylergtolbert)](https://www.threads.net/@tylergtolbert)
- [Substack](https://tylergtolbert.substack.com)
- [npm (~shatteredsovereign)](https://www.npmjs.com/~shatteredsovereign)
- [VS Code Marketplace](https://marketplace.visualstudio.com/publishers/TylerTolbert)
- [Open VSX](https://open-vsx.org/namespace/TylerTolbert)
- [LinkedIn](https://www.linkedin.com/in/tyler-tolbert-94ba631a3)
- [Instagram (@tylergtolbert)](https://www.instagram.com/tylergtolbert)
- [Bluesky](https://bsky.app/profile/tylertolbertai.bsky.social)
- [Hacker News](https://news.ycombinator.com/user?id=TylerGTolbert)
