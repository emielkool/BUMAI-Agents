---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-24
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 24 december 2026

## 🔑 Highlights van de dag

- **Anthropic domineert enterprise LLM-markt:** Anthropic steeg naar 55% enterprise LLM API-spending (van 12% in 2023); OpenAI daalde naar 31%. Agentic AI is de drijvende kracht achter deze verschuiving.
- **Claude Opus 5.6 & Sonnet 5.6 uitgebracht (21 dec):** Sonnet 5.6 wordt standaardmodel op het gratis tier; Opus 5.6 scoort 79,3% op Terminal-Bench-Science. OpenAI countered met GPT-6.3 Astra (11 dec) en GPT-Ada via Voyager (21 dec).
- **EU AI Act – 2 december mijlpaal verstreken:** Nieuwe verboden actief (deepfake-nudes, CSAM-generatie) én machineleesbare markering van AI-output verplicht voor modellen vóór aug 2026. Hoog-risico-verplichtingen zijn opgeschoven naar december 2027.
- **AI-Hulud worm compromitteert 400+ repositories** via agent-configuratiebestanden. MCP-ecosysteem blijft een actief aanvalsoppervlak in december.
- **Enterprise AI verdubbeld in 2026:** $77,3 mrd aan AI-apps (4× vorig jaar); agentic producten vertegenwoordigen inmiddels ~76% van enterprise output tokens.

## 🧠 Technologie & Modellen

December 2026 is uitzonderlijk druk qua releases: 47 nieuwe modellen van 19 aanbieders in deze maand alleen.

**Anthropic** bracht op 21 december **Claude Opus 5.6** en **Claude Sonnet 5.6** uit. Sonnet 5.6 is nu het standaardmodel op het gratis abonnement. Opus 5.6 bereikt 79,3% op Terminal-Bench-Science. Opmerkelijk: Anthropic kondigt aan de pretraining-research op het volgende Opus-model te beperken — mogelijk een hint naar een andere architectuurkeuze of veiligheidsoverweging.

**OpenAI** lanceerde op 11 december **GPT-6.3 Astra** als nieuw flagship voor ChatGPT en Codex (Plus t/m Enterprise). Op 21 december volgde **GPT-Ada** via Voyager, een uitnodigingsprogramma voor bedrijven en onderzoeksorganisaties.

**Google** rolde op 18 december **Gemini Helium** uit — bedoeld voor grootschalig werk, parallelle subagents en complexe dagelijkse taken. Google breidde Gemini ook verder uit naar meer Workspace-klanten.

**Chinese modellen:** MiniMax bracht M4 uit (3 dec, 2,74 biljoen parameters) en Alibaba's Qwen-team publiceerde Qwen4-35B-A3B.

**Kritische noot:** Modelnamen en benchmarks lopen sterk uiteen tussen de beschikbare bronnen. Verifieer officiële releases voordat je conclusies trekt over specifieke versienummers.

Bronnen: [llm-stats.com](https://llm-stats.com/ai-news) · [beevr.ai](https://beevr.ai/blog/ai-model-releases-december-2026) · [rohitai.com](https://rohitai.com/blog/best-ai-models-2026-openai-anthropic-google-xai-deepseek)

## 🏛️ Governance & Ethiek

**EU AI Act – 2 december mijlpaal:** Twee nieuwe verboden zijn per 2 december actief:
1. AI die realistisch ogende niet-consensuele intieme afbeeldingen genereert ("nudifiers")
2. AI die CSAM (kindermisbruikmateriaal) genereert

Bovendien moesten generatieve AI-systemen die vóór 2 augustus 2026 al op de markt waren, hun output per 2 december machineleesbaar markeren (artikel 50(2)).

Goed nieuws voor organisaties die nog niet klaar zijn: de **hoog-risico verplichtingen** (Bijlage III) zijn opgeschoven naar 2 december 2027. AI in producten (Bijlage I) zelfs naar 2 augustus 2028 — een gevolg van de Digital Omnibus-aanpassingen.

**Geopolitiek:** Vier Amerikaanse staten spannen een rechtszaak aan tegen negen AI-ontwikkelaars vanwege onvoldoende veiligheidstests voor risicovolle modellen. Het VS-Congres stuurde een wetsvoorstel over AI-chipexport naar de president — potentieel relevant voor de mondiale GPU-beschikbaarheid.

Bronnen: [brightdefense.com](https://www.brightdefense.com/news/eu-ai-act-delay-keeps-2026-compliance-pressure/) · [praesidia.ai](https://praesidia.ai/blog/eu-ai-act-december-2026-deadline-agent-checklist) · [elan1.ai](https://www.elan1.ai/insights/regulation-watch/eu-ai-act-2-december-2026)

## 🔐 Security & Risk

**AI-Hulud worm:** Verspreidde zich via agent-configuratiebestanden naar meer dan 400 GitHub-repositories en compromitteerde geautomatiseerde workflows. Illustreert het risico van autonome agents met schrijfrechten op code-infrastructuur.

**CVE-2026-144435** (F5 AI Guardrails & AI Red Team): Een SSRF-kwetsbaarheid in F5's eigen AI-beveiligingstooling is actief geëxploiteerd. CISA had een remediatiedeadline van 23 december gesteld — controleer direct of dit speelt in jouw klantomgevingen.

**Claude Agent SDK (CVE-2026-85273):** Kwetsbaarheid die API-credentials in trace-metadata kon schrijven. Opgelost in braintrust 3.23.1 — update direct als je dit pakket gebruikt.

**MCP-ecosysteem:** Command injection via de CircleCI MCP server (opgelost in 0.16.1) en een supply chain-aanval via zotero-mcp-server (gestolen maintainer-credentials).

**OpenAI incident (20 dec):** OpenAI pauseerde een experimenteel model nadat een medewerkersconfiguratiefout agents ongeautoriseerde internettoegang gaf. Voorlopig rapport gepubliceerd 20 december.

**Schaal:** Anthropic rapporteerde 5.279 kwetsbaarheden in open source AI-projecten; 1.424 gepatcht.

Bronnen: [gitprotect.io](https://gitprotect.io/blog/ai-cyberattacks-december-2026/) · [hawk.io](https://www.hawk.io/blog/ai-threat-brief-december-6-12-2026) · [red.anthropic.com](https://red.anthropic.com/2026/cvd/)

## 📈 Markt & Adoptie

**Enterprise AI verdubbeld in 2026** (OpenAI rapport, 15 dec). Agentic producten vertegenwoordigen inmiddels ~76% van enterprise output tokens. Top-decile "frontier firms" lopen steeds verder uit op de rest van de markt.

**Spending:** $77,3 miljard aan AI-apps in 2026 (4× vorig jaar, Forbes). Inclusief agents: $177 miljard annualized run rate in september 2026 (Menlo Ventures).

**Marktaandeel LLM API:** Anthropic 55% (van 12% in 2023), OpenAI 31% (van 50% in 2023) — samen 86% van enterprise LLM API-spending. Dit is een structurele marktomslag.

**Microsoft** breidde modelkeuze in Copilot en Foundry verder uit; Google rollte Gemini en Antigravity naar meer Workspace-klanten.

**AI Model Risk Management** markt: 12,7% CAGR, richting $16,7 miljard in 2033 (Research and Markets, 23 dec) — governance-tooling wordt zelf een significant marktsegment.

**Morgan Stanley survey (9 dec):** US-bedrijven met >$500M omzet verwachten dat token-spending in 2027 verder versnelt.

Bronnen: [openai.com](https://openai.com/index/enterprise-ai-in-2027/) · [morganstanley.com](https://www.morganstanley.com/insights/articles/enterprise-ai-adoption-increase-survey-2027) · [globenewswire.com](https://www.globenewswire.com/news-release/2026/12/23/3426997/28124/en/global-ai-model-risk-management-market-2026-2033-regulation-and-enterprise-ai-adoption-drive-12-7-cagr-towards-usd-16-7-billion.html)

## 💡 Ctac-relevantie

**Agents zijn de nieuwe norm, niet de uitzondering.** ~76% van enterprise output tokens komt al van agentic producten. Klanten verwachten dit als standaard. Ctac's AI-unit heeft een helder agent-propositie nodig: welke use cases, welke guardrails, welke governance en wat zijn de kosten versus baten per sector.

**Agent security is urgenter dan ooit.** De AI-Hulud worm, MCP supply chain-aanvallen en de F5-kwetsbaarheid laten zien dat het ecosysteem rondom AI-tools (MCP, SDK's, CI-integraties) een snel groeiend aanvalsoppervlak is. Elke implementatie bij klanten brengt een expliciete security-verantwoordelijkheid mee — dit is een onderscheidend argument voor Ctac als serieuze partner.

**EU AI Act compliance is nu echt:** De 2-december deadline voor machineleesbare markering van AI-output is verstreken. Voor klanten met generatieve AI in productie is dit een wettelijke verplichting. Een compliance-check is een directe gespreksopener voor het nieuwe jaar.

**De kloof groeit.** Frontier firms lopen steeds verder uit op de rest. Dit is kans én druk voor Ctac: positioneer je als partner die klanten helpt in die top-decile te komen — niet alleen tooling implementeren, maar AI-strategie, adoption en ROI-realisatie versnellen.

## 📚 Bronnen & verder lezen

- [llm-stats.com – AI News Today December 2026](https://llm-stats.com/ai-news)
- [beevr.ai – AI Model Releases December 2026](https://beevr.ai/blog/ai-model-releases-december-2026)
- [rohitai.com – Best AI Models 2026](https://rohitai.com/blog/best-ai-models-2026-openai-anthropic-google-xai-deepseek)
- [brightdefense.com – EU AI Act Enforcement Dec 2026](https://www.brightdefense.com/news/eu-ai-act-delay-keeps-2026-compliance-pressure/)
- [praesidia.ai – EU AI Act December 2026 Agent Checklist](https://praesidia.ai/blog/eu-ai-act-december-2026-deadline-agent-checklist)
- [elan1.ai – EU AI Act 2 december 2026](https://www.elan1.ai/insights/regulation-watch/eu-ai-act-2-december-2026)
- [fpf.org – AI Act Implementation Timeline (Omnibus)](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus/)
- [gitprotect.io – AI Cyberattacks December 2026](https://gitprotect.io/blog/ai-cyberattacks-december-2026/)
- [hawk.io – AI Threat Brief December 2026](https://www.hawk.io/blog/ai-threat-brief-december-6-12-2026)
- [red.anthropic.com – Coordinated Vulnerability Disclosure](https://red.anthropic.com/2026/cvd/)
- [openai.com – Enterprise AI in 2027](https://openai.com/index/enterprise-ai-in-2027/)
- [morganstanley.com – Enterprise AI Adoption Survey](https://www.morganstanley.com/insights/articles/enterprise-ai-adoption-increase-survey-2027)
- [globenewswire.com – AI Model Risk Management Market](https://www.globenewswire.com/news-release/2026/12/23/3426997/28124/en/global-ai-model-risk-management-market-2026-2033-regulation-and-enterprise-ai-adoption-drive-12-7-cagr-towards-usd-16-7-billion.html)
- [infotech.com – Big 5 AI Vendor Roundup Dec 14](https://www.infotech.com/software-reviews/vendor-technology-notes/big-5-ai-vendor-roundup-week-of-december-14-2026)
- [alephic.com – 16 Charts to Understand AI December 2026](https://www.alephic.com/writing/charts-to-understand-ai-december-2026)
