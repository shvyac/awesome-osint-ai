# awesome-osint-ai [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版 / Japanese](README.ja.md)

A curated list of **AI / LLM / MCP tools for OSINT** (open-source intelligence): agents, MCP servers, situational-awareness dashboards, GEOINT, local LLMs for private analysis, and Japan-focused public data sources.

Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b). Pull requests welcome.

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

- [jivoi/awesome-osint](https://github.com/jivoi/awesome-osint) ![](https://shvyac.github.io/b/jivoi/awesome-osint.svg) - The long-standing general OSINT list.
- [cipher387/osint_stuff_tool_collection](https://github.com/cipher387/osint_stuff_tool_collection) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/cipher387/osint_stuff_tool_collection.svg) - Collection of several hundred online OSINT tools.
- [Astrosp/Awesome-OSINT-List](https://github.com/Astrosp/Awesome-OSINT-List) ![](https://shvyac.github.io/b/Astrosp/Awesome-OSINT-List.svg) - Broad OSINT tools collection, includes AI tools.
- [ubikron/Awesome-AI-OSINT](https://github.com/ubikron/Awesome-AI-OSINT) ![](https://shvyac.github.io/b/ubikron/Awesome-AI-OSINT.svg) - Articles, videos, and tools on using AI for OSINT.
- [soxoj/awesome-osint-mcp-servers](https://github.com/soxoj/awesome-osint-mcp-servers) ![](https://shvyac.github.io/b/soxoj/awesome-osint-mcp-servers.svg) - Curated list of OSINT MCP servers.
- [shvyac/awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/shvyac/awesome-local-llm.svg) - Local LLM tools list (companion list).
- [llm-jp/awesome-japanese-llm](https://github.com/llm-jp/awesome-japanese-llm) ![](https://shvyac.github.io/b/llm-jp/awesome-japanese-llm.svg) - Overview of Japanese LLMs.
- [taishi-i/awesome-japanese-nlp-resources](https://github.com/taishi-i/awesome-japanese-nlp-resources) ![](https://shvyac.github.io/b/taishi-i/awesome-japanese-nlp-resources.svg) - Japanese NLP libraries, LLMs, dictionaries, corpora, and datasets.
- [frangelbarrera/OSINT-BIBLE](https://github.com/frangelbarrera/OSINT-BIBLE) ![](https://shvyac.github.io/b/frangelbarrera/OSINT-BIBLE.svg) - OSINT field guide covering tools, AI-assisted intelligence, investigation workflows, verification, GEOINT, OPSEC, and ethics.

## AI agents & frameworks

- [OpenOSINT/OpenOSINT](https://github.com/OpenOSINT/OpenOSINT) ![](https://shvyac.github.io/b/OpenOSINT/OpenOSINT.svg) - Open-source OSINT agent: 21 public-source tools behind natural-language chat, an MCP server, and a Claude Code plugin; passive by default, no API keys needed to start, works with hosted or local models. Authorized research only.
- [7onez/cti-expert](https://github.com/7onez/cti-expert) ![](https://shvyac.github.io/b/7onez/cti-expert.svg) - Cyber threat intelligence and OSINT analysis skill for Claude Code / Codex: 120+ commands, 79 typed MCP tools, a deterministic case pipeline, and ICD-203-style reports; no API keys needed for the core.
- [ThreatRecall/zettelforge](https://github.com/ThreatRecall/zettelforge) ![](https://shvyac.github.io/b/ThreatRecall/zettelforge.svg) - Agentic memory for CTI: STIX knowledge graphs, threat-actor alias resolution, offline-first RAG, MCP server.

## MCP servers

- [marc-shade/world-intel-mcp](https://github.com/marc-shade/world-intel-mcp) ![](https://shvyac.github.io/b/marc-shade/world-intel-mcp.svg) - 160-tool MCP server for real-time global intelligence from free public APIs (no paid API keys), with cited situation briefs, dated observation history, and geofences.
- [damionrashford/RivalSearchMCP](https://github.com/damionrashford/RivalSearchMCP) ![](https://shvyac.github.io/b/damionrashford/RivalSearchMCP.svg) - Deterministic research MCP server (FastMCP 3): 5-engine web search, 9-platform social search, 6 academic databases, news aggregation, entity profiles. No API keys.
- [w0h1v/mcp-shodan](https://github.com/w0h1v/mcp-shodan) ![](https://shvyac.github.io/b/w0h1v/mcp-shodan.svg) - MCP server for Shodan: internet-connected device search, IP reconnaissance, DNS lookups, and CVE/CPE vulnerability intelligence (Shodan API key required).
- [w0h1v/mcp-maigret](https://github.com/w0h1v/mcp-maigret) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/w0h1v/mcp-maigret.svg) - MCP server that lets AI agents run maigret (username search across thousands of sites) via Docker; works with Claude Code and other MCP clients.

## Situational awareness & GEOINT

- [koala73/worldmonitor](https://github.com/koala73/worldmonitor) ![](https://shvyac.github.io/b/koala73/worldmonitor.svg) - Real-time global intelligence dashboard: AI news aggregation, geopolitical and infrastructure monitoring.
- [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) ![](https://shvyac.github.io/b/bilawalsidhu/gods-eye-view.svg) - Browser-based 3D globe with live open spatial-intelligence data (satellites, flights).
- [AndrewCTF/velocity](https://github.com/AndrewCTF/velocity) ![](https://shvyac.github.io/b/AndrewCTF/velocity.svg) - Self-hosted flight and ship tracker (ADS-B / AIS) that keeps its own history for replay, with a 3D globe and an MCP server. No API keys.
- [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Oldcircle/geo-sleuth.svg) - Agent skill (Claude Code, Codex, Cursor, Gemini CLI, etc.) that works out where a photo was taken from OpenStreetMap geometry, elevation skylines, satellite imagery and street view, and shows its reasoning.

## Local LLM for private analysis

Running models on your own machine keeps sensitive investigation material (documents, notes, case files) off third-party servers. Pair these with the agents above.

- [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) ![](https://shvyac.github.io/b/ggml-org/llama.cpp.svg) - LLM inference in C/C++; the foundation of many local tools.
- [ollama/ollama](https://github.com/ollama/ollama) ![](https://shvyac.github.io/b/ollama/ollama.svg) - Get up and running with open-weight models locally.
- [vllm-project/vllm](https://github.com/vllm-project/vllm) ![](https://shvyac.github.io/b/vllm-project/vllm.svg) - High-throughput, memory-efficient inference and serving engine (GPU servers).
- [open-webui/open-webui](https://github.com/open-webui/open-webui) ![](https://shvyac.github.io/b/open-webui/open-webui.svg) - Self-hosted AI interface supporting Ollama and OpenAI-compatible APIs, with RAG.
- [janhq/jan](https://github.com/janhq/jan) ![](https://shvyac.github.io/b/janhq/jan.svg) - Open-source ChatGPT alternative that runs 100% offline.
- [mozilla-ai/llamafile](https://github.com/mozilla-ai/llamafile) ![](https://shvyac.github.io/b/mozilla-ai/llamafile.svg) - Distribute and run LLMs as a single file.
- [zylon-ai/private-gpt](https://github.com/zylon-ai/private-gpt) ![](https://shvyac.github.io/b/zylon-ai/private-gpt.svg) - API layer for private AI apps on local models: RAG, tools, MCP.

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

- [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) ![](https://shvyac.github.io/b/sherlock-project/sherlock.svg) - Find social media accounts by username.
- [soxoj/maigret](https://github.com/soxoj/maigret) ![](https://shvyac.github.io/b/soxoj/maigret.svg) - Collect a username-based profile from about 6,000 sites.
- [smicallef/spiderfoot](https://github.com/smicallef/spiderfoot) ![](https://shvyac.github.io/b/smicallef/spiderfoot.svg) - Automated OSINT for threat intelligence and attack-surface mapping.
- [laramies/theHarvester](https://github.com/laramies/theHarvester) ![](https://shvyac.github.io/b/laramies/theHarvester.svg) - Emails, subdomains, and names harvesting.
- [lissy93/web-check](https://github.com/lissy93/web-check) ![](https://shvyac.github.io/b/lissy93/web-check.svg) - All-in-one website analysis.
- [gildas-lormeau/SingleFile](https://github.com/gildas-lormeau/SingleFile) ![](https://shvyac.github.io/b/gildas-lormeau/SingleFile.svg) - Save a faithful single-file copy of a web page (evidence preservation).

## Contributing

Add entries via pull request: one line per tool, alphabetical within a section, with a short factual description. Offensive-only or privacy-invasive tools targeting individuals will not be accepted.

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
