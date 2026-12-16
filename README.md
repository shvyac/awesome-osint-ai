# awesome-osint-ai [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版 / Japanese](README.ja.md)

A curated list of **AI / LLM / MCP tools for OSINT** (open-source intelligence): agents, MCP servers, situational-awareness dashboards, GEOINT, local LLMs for private analysis, and Japan-focused public data sources.

⭐ badges show live GitHub star counts (via shields.io); release badges show the date of the latest GitHub release (YYYY/MM/DD, as of the last refresh); last-commit badges show live commit activity (via shields.io). Pull requests welcome.

> **Ethics & legality**: Use these resources only for lawful, authorized purposes (security research, journalism, due diligence, trust & safety). Respect privacy, platform terms of service, and local law (e.g. APPI in Japan, GDPR in the EU). Do not use them to stalk, harass, or dox.

## Contents

- [Related awesome lists](#related-awesome-lists)
- [AI agents & frameworks](#ai-agents--frameworks)
- [MCP servers](#mcp-servers)
- [Situational awareness & GEOINT](#situational-awareness--geoint)
- [Local LLM for private analysis](#local-llm-for-private-analysis)
- [Japan-focused public sources](#japan-focused-public-sources)
- [Classic OSINT tools (building blocks)](#classic-osint-tools-building-blocks)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## Related awesome lists

- [jivoi/awesome-osint](https://github.com/jivoi/awesome-osint) ![GitHub stars](https://img.shields.io/github/stars/jivoi/awesome-osint?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/jivoi/awesome-osint?style=flat) - The long-standing general OSINT list.
- [cipher387/osint_stuff_tool_collection](https://github.com/cipher387/osint_stuff_tool_collection) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/cipher387/osint_stuff_tool_collection?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/cipher387/osint_stuff_tool_collection?style=flat) - Collection of several hundred online OSINT tools.
- [Astrosp/Awesome-OSINT-List](https://github.com/Astrosp/Awesome-OSINT-List) ![GitHub stars](https://img.shields.io/github/stars/Astrosp/Awesome-OSINT-List?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Astrosp/Awesome-OSINT-List?style=flat) - Broad OSINT tools collection, includes AI tools.
- [ubikron/Awesome-AI-OSINT](https://github.com/ubikron/Awesome-AI-OSINT) ![GitHub stars](https://img.shields.io/github/stars/ubikron/Awesome-AI-OSINT?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ubikron/Awesome-AI-OSINT?style=flat) - Articles, videos, and tools on using AI for OSINT.
- [soxoj/awesome-osint-mcp-servers](https://github.com/soxoj/awesome-osint-mcp-servers) ![GitHub stars](https://img.shields.io/github/stars/soxoj/awesome-osint-mcp-servers?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/soxoj/awesome-osint-mcp-servers?style=flat) - Curated list of OSINT MCP servers.
- [shvyac/awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-local-llm?style=flat) - Local LLM tools list (companion list).
- [llm-jp/awesome-japanese-llm](https://github.com/llm-jp/awesome-japanese-llm) ![GitHub stars](https://img.shields.io/github/stars/llm-jp/awesome-japanese-llm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/llm-jp/awesome-japanese-llm?style=flat) - Overview of Japanese LLMs.
- [taishi-i/awesome-japanese-nlp-resources](https://github.com/taishi-i/awesome-japanese-nlp-resources) ![GitHub stars](https://img.shields.io/github/stars/taishi-i/awesome-japanese-nlp-resources?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/taishi-i/awesome-japanese-nlp-resources?style=flat) - Japanese NLP libraries, LLMs, dictionaries, corpora, and datasets.
- [frangelbarrera/OSINT-BIBLE](https://github.com/frangelbarrera/OSINT-BIBLE) ![GitHub stars](https://img.shields.io/github/stars/frangelbarrera/OSINT-BIBLE?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/frangelbarrera/OSINT-BIBLE?style=flat) - OSINT field guide covering tools, AI-assisted intelligence, investigation workflows, verification, GEOINT, OPSEC, and ethics.

## AI agents & frameworks

- [OpenOSINT/OpenOSINT](https://github.com/OpenOSINT/OpenOSINT) ![GitHub stars](https://img.shields.io/github/stars/OpenOSINT/OpenOSINT?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/OpenOSINT/OpenOSINT?style=flat) - Open-source OSINT agent: 21 public-source tools behind natural-language chat, an MCP server, and a Claude Code plugin; passive by default, no API keys needed to start, works with hosted or local models. Authorized research only.
- [7onez/cti-expert](https://github.com/7onez/cti-expert) ![GitHub stars](https://img.shields.io/github/stars/7onez/cti-expert?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/7onez/cti-expert?style=flat) - Cyber threat intelligence and OSINT analysis skill for Claude Code / Codex: 120+ commands, 79 typed MCP tools, a deterministic case pipeline, and ICD-203-style reports; no API keys needed for the core.
- [ThreatRecall/zettelforge](https://github.com/ThreatRecall/zettelforge) ![GitHub stars](https://img.shields.io/github/stars/ThreatRecall/zettelforge?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ThreatRecall/zettelforge?style=flat) - Agentic memory for CTI: STIX knowledge graphs, threat-actor alias resolution, offline-first RAG, MCP server.

## MCP servers

- [marc-shade/world-intel-mcp](https://github.com/marc-shade/world-intel-mcp) ![GitHub stars](https://img.shields.io/github/stars/marc-shade/world-intel-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/marc-shade/world-intel-mcp?style=flat) - 160-tool MCP server for real-time global intelligence from free public APIs (no paid API keys), with cited situation briefs, dated observation history, and geofences.
- [damionrashford/RivalSearchMCP](https://github.com/damionrashford/RivalSearchMCP) ![GitHub stars](https://img.shields.io/github/stars/damionrashford/RivalSearchMCP?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F04%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/damionrashford/RivalSearchMCP?style=flat) - Deterministic research MCP server (FastMCP 3): 5-engine web search, 9-platform social search, 6 academic databases, news aggregation, entity profiles. No API keys.
- [w0h1v/mcp-shodan](https://github.com/w0h1v/mcp-shodan) ![GitHub stars](https://img.shields.io/github/stars/w0h1v/mcp-shodan?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/w0h1v/mcp-shodan?style=flat) - MCP server for Shodan: internet-connected device search, IP reconnaissance, DNS lookups, and CVE/CPE vulnerability intelligence (Shodan API key required).
- [w0h1v/mcp-maigret](https://github.com/w0h1v/mcp-maigret) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/w0h1v/mcp-maigret?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/w0h1v/mcp-maigret?style=flat) - MCP server that lets AI agents run maigret (username search across thousands of sites) via Docker; works with Claude Code and other MCP clients.

## Situational awareness & GEOINT

- [koala73/worldmonitor](https://github.com/koala73/worldmonitor) ![GitHub stars](https://img.shields.io/github/stars/koala73/worldmonitor?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/koala73/worldmonitor?style=flat) - Real-time global intelligence dashboard: AI news aggregation, geopolitical and infrastructure monitoring.
- [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) ![GitHub stars](https://img.shields.io/github/stars/bilawalsidhu/gods-eye-view?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/bilawalsidhu/gods-eye-view?style=flat) - Browser-based 3D globe with live open spatial-intelligence data (satellites, flights).
- [AndrewCTF/velocity](https://github.com/AndrewCTF/velocity) ![GitHub stars](https://img.shields.io/github/stars/AndrewCTF/velocity?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/AndrewCTF/velocity?style=flat) - Self-hosted flight and ship tracker (ADS-B / AIS) that keeps its own history for replay, with a 3D globe and an MCP server. No API keys.
- [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/Oldcircle/geo-sleuth?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Oldcircle/geo-sleuth?style=flat) - Agent skill (Claude Code, Codex, Cursor, Gemini CLI, etc.) that works out where a photo was taken from OpenStreetMap geometry, elevation skylines, satellite imagery and street view, and shows its reasoning.

## Local LLM for private analysis

Running models on your own machine keeps sensitive investigation material (documents, notes, case files) off third-party servers. Pair these with the agents above.

- [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) ![GitHub stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ggml-org/llama.cpp?style=flat) - LLM inference in C/C++; the foundation of many local tools.
- [ollama/ollama](https://github.com/ollama/ollama) ![GitHub stars](https://img.shields.io/github/stars/ollama/ollama?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ollama/ollama?style=flat) - Get up and running with open-weight models locally.
- [vllm-project/vllm](https://github.com/vllm-project/vllm) ![GitHub stars](https://img.shields.io/github/stars/vllm-project/vllm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/vllm-project/vllm?style=flat) - High-throughput, memory-efficient inference and serving engine (GPU servers).
- [open-webui/open-webui](https://github.com/open-webui/open-webui) ![GitHub stars](https://img.shields.io/github/stars/open-webui/open-webui?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/open-webui/open-webui?style=flat) - Self-hosted AI interface supporting Ollama and OpenAI-compatible APIs, with RAG.
- [janhq/jan](https://github.com/janhq/jan) ![GitHub stars](https://img.shields.io/github/stars/janhq/jan?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/janhq/jan?style=flat) - Open-source ChatGPT alternative that runs 100% offline.
- [mozilla-ai/llamafile](https://github.com/mozilla-ai/llamafile) ![GitHub stars](https://img.shields.io/github/stars/mozilla-ai/llamafile?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mozilla-ai/llamafile?style=flat) - Distribute and run LLMs as a single file.
- [zylon-ai/private-gpt](https://github.com/zylon-ai/private-gpt) ![GitHub stars](https://img.shields.io/github/stars/zylon-ai/private-gpt?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/zylon-ai/private-gpt?style=flat) - API layer for private AI apps on local models: RAG, tools, MCP.

## Japan-focused public sources

Official Japanese open data and registries that are useful for lawful research and due diligence. These are web services (not GitHub repos); many offer APIs or bulk downloads, so they combine well with the local LLM and agent tools above. Check each site's terms of use and attribution rules.

### Geospatial (GEOINT)

- [GSI Maps (地理院地図)](https://maps.gsi.go.jp/) - Geospatial Information Authority of Japan (GSI) web map: topographic maps, aerial photos (including multi-era comparisons and prewar Tokyo imagery), terrain, hazard layers, and 1,800+ selectable layers.
- [GSI portal](https://www.gsi.go.jp/) - Entry point to GSI services such as the map and aerial photo viewing service and the Fundamental Geospatial Data / DEM downloads (the latter require user registration).

### Official gazette & legal

- [Kanpō (官報) official guidance](https://www.cao.go.jp/others/soumu/kanpo/) - Cabinet Office page. Since April 1, 2025 the gazette is published digitally on the "Kanpō publication site" (官報発行サイト, https://www.kanpo.go.jp/), whose electronic data is the official original. The former Internet Kanpō (インターネット版官報) ended on March 31, 2025; past issues remain available on the new site. Some notices contain personal information; do not compile or republish it as a list of individuals.
- [NDL Digital Collections (国立国会図書館デジタルコレクション)](https://dl.ndl.go.jp/) - Historical gazettes and other digitized materials from the National Diet Library.

### Corporate & company data

- [National Tax Agency Corporate Number Publication Site (法人番号公表サイト)](https://www.houjin-bangou.nta.go.jp/) - Search and bulk download of corporate numbers, names, and head-office addresses for corporations in Japan; Web-API available.
- [gBizINFO](https://info.gbiz.go.jp/) - METI service linking government-held corporate data by corporate number: subsidies, certifications, patents, procurement, financials, workplace info; REST API available.
- [EDINET](https://disclosure2.edinet-fsa.go.jp/) - Financial Services Agency disclosure system for securities reports of listed and large companies.
- [e-Stat (政府統計の総合窓口)](https://www.e-stat.go.jp/) - Japanese government statistics portal with API access.

## Classic OSINT tools (building blocks)

Many AI agents above wrap these.

- [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) ![GitHub stars](https://img.shields.io/github/stars/sherlock-project/sherlock?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/sherlock-project/sherlock?style=flat) - Find social media accounts by username.
- [soxoj/maigret](https://github.com/soxoj/maigret) ![GitHub stars](https://img.shields.io/github/stars/soxoj/maigret?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/soxoj/maigret?style=flat) - Collect a username-based profile from about 6,000 sites.
- [smicallef/spiderfoot](https://github.com/smicallef/spiderfoot) ![GitHub stars](https://img.shields.io/github/stars/smicallef/spiderfoot?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2022%2F04%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/smicallef/spiderfoot?style=flat) - Automated OSINT for threat intelligence and attack-surface mapping.
- [laramies/theHarvester](https://github.com/laramies/theHarvester) ![GitHub stars](https://img.shields.io/github/stars/laramies/theHarvester?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/laramies/theHarvester?style=flat) - Emails, subdomains, and names harvesting.
- [lissy93/web-check](https://github.com/lissy93/web-check) ![GitHub stars](https://img.shields.io/github/stars/lissy93/web-check?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/lissy93/web-check?style=flat) - All-in-one website analysis.
- [gildas-lormeau/SingleFile](https://github.com/gildas-lormeau/SingleFile) ![GitHub stars](https://img.shields.io/github/stars/gildas-lormeau/SingleFile?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F11-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/gildas-lormeau/SingleFile?style=flat) - Save a faithful single-file copy of a web page (evidence preservation).

## Contributing

Add entries via pull request: one line per tool, alphabetical within a section, with a short factual description. Offensive-only or privacy-invasive tools targeting individuals will not be accepted.

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-dev-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-dev-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-todo-mcp?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-todo-mcp?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-web-app-design?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-web-app-design?style=flat&label=%F0%9F%8D%B4)
