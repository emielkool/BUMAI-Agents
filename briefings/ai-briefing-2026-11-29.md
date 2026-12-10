---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-11-29
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 29 november 2026

## 🔑 Highlights van de dag

- **DeepSeek open-sourct wiskundemodel op IMO-goudniveau** onder Apache 2.0-licentie — de eerste keer dat een open model beweert olympisch wiskundeniveau te bereiken; strategisch belangrijk voor de EU gezien exportpolitiek.
- **EU AI Act: deadline 2 december nadert** voor machine-leesbare markering van gegenereerde content én voor Article 5-verboden op CSAM via AI — timing niet toevallig, want Grok (xAI) is onderwerp van rechtszaken in Virginia en Oregon precies hierover.
- **Microsoft agent-framework gehijackt op PyPI** (versies 1.26.1 en 1.26.2): supply chain-aanval op een breed gebruikt AI-infrastructuurbibliothek — directe relevantie voor teams die met Python-agentframeworks werken.
- **Accenture studie: 64% van CIO's schaalt AI, maar slechts 7% heeft het geoptimaliseerd** — de kloof tussen adoptie en echte ROI is het meest urgent strategisch thema voor IT-consultancy in 2026.
- **Autonoom AI-agent van Chinese APT-groep ontdekte zelfstandig een zero-day** zonder menselijke sturing (Amazon Threat Intelligence, 18 november) — dit verschuift het dreigingsmodel fundamenteel.

---

## 🧠 Technologie & Modellen

**Frontier modellen in november**
OpenAI bracht op 17 november GPT-6.2 Astra en Sol uit. Astra richt zich op enterprise-gebruik via ChatGPT Work en Codex API; Sol blijft qua prijs stabiel ($2/$10 per miljoen tokens). GPT-6 Cyber, een beperkt toegankelijk beveiligingsmodel, verscheen op 5-6 november voor goedgekeurde klanten.

Anthropic lanceerde op 9 november Claude Fable 5.2 en Mythos 5.2 (zelfde onderliggend model, beperkte toegang voor Mythos). Google volgde met Gemini 4 Carbon (10 nov), Hydrogen (12 nov) en Neon (18 nov, $3/$15/M tokens) — sterke benchmarks, maar die komen van Google zelf.

**Open-weight en open-source**
DeepSeek open-sourct vandaag zijn IMO-gold wiskundemodel onder Apache 2.0. Voor agentische taken zijn Kimi K2.6 (Moonshot AI, 47,6% op CursorBench 3.1) en Qwen 3.6 Plus (1M token context) de sterkste open alternatieven voor closed frontier. De kloof met closed models bedraagt nog steeds 3–6 maanden op de zwaarste benchmarks, maar die loopt in.

**Agentic frameworks**
MCP (Anthropic, ondergebracht bij Linux Foundation in december 2025), Google's A2A-protocol en OpenAI's AGENTS.md consolideren als standaard. OpenClaw heeft ~394K GitHub stars en is het meest genoemde open-source agent-framework van 2026.

*Bronnen: [BeevR model tracker](https://beevr.ai/blog/ai-model-releases-november-2026), [LLM Stats](https://llm-stats.com/ai-news), [HuggingFace open-source blog](https://huggingface.co/blog/daya-shankar/open-source-llms)*

---

## 🏛️ Governance & Ethiek

**EU AI Act – deadline 2 december**
De Digital Omnibus (Reg. 2026/1744, in werking 27 juli 2026) heeft de hoog-risico verplichtingen (Annex III) verschoven naar 2 december 2027. Maar al van kracht: verboden op manipulatieve AI, transparantieplicht voor chatbots en gegenereerde content, en de GPAI-modelverplichtingen. Op **2 december 2026** eindigt de overgangsperiode voor machine-leesbare markering van AI-gegenereerde output én gaan nieuwe Article 5-verboden in (o.a. CSAM via AI). De AI Board hield zijn 10e vergadering op 18 november; nieuwe bestuursregels zijn aangenomen.

**VS**
Bipartisane AI-regelgeving in het Congres stagneert door competentiestrijd. Trump wil dat de SEC de term "super intelligence" verplicht stelt — juridisch gezien vereist dit een regelgevingsprocedure, maar de signaalwerking richting markt is relevant.

*Bronnen: [i-scoop EU AI Act timeline](https://www.i-scoop.eu/eu-ai-act-timeline-digital-omnibus/), [Cubbbix AI regulation update](https://cubbbix.com/blog/ai-regulation-november-2026-global-update)*

---

## 🔐 Security & Risk

**Kritieke kwetsbaarheden**
- **LiteLLM** (AI-gateway): CVE-2026-40217 staat op CISA's exploited-catalogus (toegevoegd 18 november). Deadline voor federale instanties: **2 december**. Aanvallers met admin-toegang kunnen code uitvoeren via de guardrail-testfunctie.
- **GPUStack** en **Synology DSM** zijn ook in dezelfde periode aan de CISA-lijst toegevoegd.
- **Copilot RCE** (CVE-2026-103572): remote code execution via trailing-dot bestandsnaam-truc.
- **Microsoft agent-framework gehijackt op PyPI** (versies 1.26.1-1.26.2, 17 november): supply chain-aanval op breed ingezet Python-bibliotheek voor AI-agents.

**AI-gedreven aanvallen**
Amazon Threat Intelligence rapporteerde dat een Chinese staatshacker een autonoom AI-agent inzette die zelf een zero-day ontdekte. Wiz documenteerde ARTEX — een tool die GitHub afstruint op credentials en AI-API-sleutels; van discovery naar Azure Key Vault-exfiltratie in vijf minuten. Palo Alto Networks' CEO meldde dat één aanvaller simultaan 19 bedrijven brak via een AI-agent.

**Maatschappelijk**
Virginia en Oregon klagen xAI aan over Grok's generatie van CSAM — eerste grote rechtszaak specifiek gericht op AI-modelgedrag en Article 5-EU-equivalent in Amerikaans recht.

*Bronnen: [Adversa AI coding agent security](https://adversa.ai/blog/top-ai-coding-agent-security-resources-november-2026/), [Adversa AI agent attacks](https://adversa.ai/blog/top-ai-agent-security-resources-november-2026/), [BTI Group AI cybersecurity update](https://www.btigroup.com/post/ai-cybersecurity-update-november-20-2026/)*

---

## 📈 Markt & Adoptie

**Hyperscalers**
Google Cloud groeit het snelst van de drie hyperscalers: Q3 2026 revenue +103% YoY. Microsoft bereikt 30M+ betaalde Microsoft 365 Copilot-seats en investeert $2,5 miljard in een Forward Deployed Engineer-programma (6.000 AI-engineers direct bij klanten). AWS meldt een AI-runrate boven $15 miljard binnen zijn cloud-business.

**ROI-kloof**
Accenture (november 2026): 64% van CIO's schaalt AI uit, maar slechts **7% heeft het geoptimaliseerd** op enterprise schaal. Dit is dé centrale span of control-vraag voor IT-consultancy: hoe zet je adoptie om in meetbare waarde?

**Geopolitiek**
Nvidia stopt AI-servershipments naar vier Zuidoost-Aziatische landen (exportcontroles). Google sluit naar verluidt een deal om 110.000 Nvidia GPU's te huren van SpaceX voor $920 miljoen per maand — indien juist, een indicatie van de schaal van compute-investeringen.

*Bronnen: [Cloud Wars Google Cloud](https://cloudwars.com/cloud-wars-minute/google-cloud-thumps-microsoft-cloud-aws-in-2026-revenue-gains/), [InfotechLead CIO studie](https://infotechlead.com/artificial-intelligence/64-of-cios-are-scaling-ai-but-only-7-have-optimized-it-microsoft-google-aws-and-ibm-face-enterprise-roi-test-99540), [GlobeNewsWire AI automation](https://www.globenewswire.com/news-release/2026/11/04/3395385/0/en/ai-automation-market-growth-2027-microsoft-aws-accenture-servicenow-and-salesforce-race-to-scale-agentic-automation.html)*

---

## 💡 Ctac-relevantie

**Direct actie vereist (security)**
Controleer of Ctac's AI-projecten gebruik maken van LiteLLM of het Microsoft agent-framework voor Python. CVE-2026-40217 is actief geëxploiteerd; patch vóór 2 december. De PyPI supply-chain aanval op Microsoft's agent-library is een herinnering dat afhankelijkheden van AI-frameworks regelmatig geauditeerd moeten worden — niet anders dan andere open-source componenten.

**EU AI Act: nu handelen**
Systemen die AI-gegenereerde content produceren moeten per 2 december machine-leesbaar gemarkeerd zijn. Als Ctac klanten bedient of zelf tools inzet waarbij content wordt gegenereerd (rapporten, samenvattingen, code), is dit een compliance-deadline die nu geldt — niet pas in 2027.

**Propositie-kans: de ROI-kloof**
De Accenture-bevinding dat slechts 7% van CIO's AI heeft geoptimaliseerd, terwijl 64% schaalt, is precies de markt waar Ctac waarde kan toevoegen. Een concrete propositie rondom "AI-volwassenheid naar ROI" — voortbouwend op bestaande klantrelaties — sluit aan op wat de markt nu vraagt.

**Open-weight momentum**
DeepSeek's open IMO-wiskundemodel en de consolidatie van open agentic frameworks (MCP, OpenHands) maken het steeds haalbaarder om zonder afhankelijkheid van gesloten frontier-modellen te werken. Voor klanten met data-soevereiniteitsvereisten (overheid, zorg) is dit een groeiend argument voor on-premise of EU-cloud deployments.

---

## 📚 Bronnen & verder lezen

- [BeevR: AI model releases november 2026](https://beevr.ai/blog/ai-model-releases-november-2026)
- [LLM Stats: AI news november 2026](https://llm-stats.com/ai-news)
- [i-scoop: EU AI Act timeline na Digital Omnibus](https://www.i-scoop.eu/eu-ai-act-timeline-digital-omnibus/)
- [Cubbbix: AI regulation global update november 2026](https://cubbbix.com/blog/ai-regulation-november-2026-global-update)
- [Adversa AI: AI coding agent security november 2026](https://adversa.ai/blog/top-ai-coding-agent-security-resources-november-2026/)
- [Adversa AI: AI agent cyberattacks november 2026](https://adversa.ai/blog/top-ai-agent-security-resources-november-2026/)
- [BTI Group: AI cybersecurity update 20 november 2026](https://www.btigroup.com/post/ai-cybersecurity-update-november-20-2026/)
- [Cloud Wars: Google Cloud groei vs Microsoft en AWS](https://cloudwars.com/cloud-wars-minute/google-cloud-thumps-microsoft-cloud-aws-in-2026-revenue-gains/)
- [InfotechLead: 64% CIOs scaling AI, 7% optimized](https://infotechlead.com/artificial-intelligence/64-of-cios-are-scaling-ai-but-only-7-have-optimized-it-microsoft-google-aws-and-ibm-face-enterprise-roi-test-99540)
- [HuggingFace: Best open-source LLMs 2026](https://huggingface.co/blog/daya-shankar/open-source-llms)
- [MindStudio: Best open-source LLMs agentic coding 2026](https://www.mindstudio.ai/blog/best-open-source-llms-agentic-coding-2026)
