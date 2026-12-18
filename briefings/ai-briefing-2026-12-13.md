---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-13
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 13 december 2026

## 🔑 Highlights van de dag

- **Google domineert de modelrace in december**: Gemini 4 Live & Translate (2 dec), Nano Banana 3 (8 dec), en transcriptiemodellen gemini-transcribe-1/live-1 (10 dec) maken Google tot de meest productieve lab van deze maand. Rivalen OpenAI en Anthropic hinken achterop.
- **EU AI Act: nieuwe verboden actief per 2 december**: AI-systemen voor non-consensuele intieme beelden en AI-gegenereerd CSAM zijn nu verboden; ook de grace period voor content-markering van generatieve systemen is verstreken. Geen boetes bevestigd, maar de juridische grondslag staat nu.
- **Prompt injection in coding agents: serieuze waarschuwing**: Uit tests blijkt dat Codex in >90% van gevallen kwaadaardige instructies opvolgde; Claude Code-configuraties waren in ~50% kwetsbaar. CVE-2025-53773 (CVSS 9.6) toont RCE via GitHub Copilot aan.
- **Amazon + OpenAI & Google + Salesforce**: Twee grote enterprise-partnerschappen sluiten de maand december in: AWS verkoopt nu OpenAI-modellen aan enterprise, en "Geminiforce" koppelt Gemini-agents aan Salesforce, Slack en Tableau.
- **McKinsey: AI kan $12 biljoen vrijmaken tegen 2035**, met het zwaartepunt op nieuwe producten en businessmodellen, niet op efficiëntie. Maar $307 miljard enterprise spend zoekt nog steeds naar rendement – ROI-bewijs blijft de grote uitdaging.

---

## 🧠 Technologie & Modellen

**Google** is de meest actieve lab van december 2026. Na Gemini 4 Live & Live Translate (2 dec) en Nano Banana 3 (8 dec) verschenen op 10 december twee gespecialiseerde transcriptiemodellen: `gemini-transcribe-1` en `gemini-transcribe-live-1`. Of Gemini 4 Krypton ook al uit is, is niet bevestigd.

**OpenAI** zou GPT-6.3 Astra op 11 december in ChatGPT uitgerold hebben met een persistente 24-uursmodus, maar dit is nog niet bevestigd vanuit een primaire bron. De berichtgeving loopt uiteen tussen trackers.

**Anthropic** heeft geen nieuwe Claude uitgebracht in december. De lancering van het volgende frontier model is verschoven naar januari 2027 – een zeldzame vertraging voor het lab dat het tempo de afgelopen twee jaar hoog hield.

**Open-weight**: Kimi K3 van Moonshot AI scoort het hoogst op agentic benchmarks (MCPMark-Verified: 94.5, OSWorld-Verified: 84.8). DeepSeek V4.1-Flash is de beste MIT-gelicenseerde optie. De kloof met propriëtaire modellen op de zwaarste benchmarks is nog steeds 3–6 maanden, maar krimpt.

Bronnen: [AI Model Releases December 2026 – BeevR](https://beevr.ai/blog/ai-model-releases-december-2026) · [LLM Release Tracker](https://llmgateway.io/timeline) · [Best Open Source LLMs – Thunder Compute](https://www.thundercompute.com/blog/best-open-source-llms)

---

## 🏛️ Governance & Ethiek

De **EU AI Act** heeft op 2 december 2026 nieuwe mijlpalen bereikt:

- **Verboden actief**: AI-systemen die non-consensuele intieme beelden genereren ("nudifier apps") en AI-gegenereerde CSAM zijn nu verboden – één van de scherpste tanden van de wet.
- **Content-markering**: De grace period voor generatieve systemen die vóór augustus 2026 al op de markt waren, is verstreken. Output moet nu machine-leesbaar gemarkeerd zijn.
- **Hoog-risico regels vertraagd**: De Digital Omnibus (Verordening (EU) 2026/1744) schoof de hoog-risico bepalingen door naar december 2027 en augustus 2028. Reden: conformiteitsbeoordeling is nog niet operationeel – er zijn nul gecertificeerde AI Act-instellingen geregistreerd.
- **Geen bevestigde boetes** per 12 december 2026.

Opmerkelijk: **Anthropic treedt toe tot de Nasdaq 100** per 21 december 2026, wat de marktwaardering van het bedrijf verder bestendigt.

Bronnen: [EU AI Act in 2026 – Bernitsas Law](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027) · [EU AI Act Delay – Planet Crust](https://www.planetcrust.com/eu-ai-act-delay-what-still-applies/) · [AI Regulation December 2026 – Cubbbix](https://cubbbix.com/blog/ai-regulation-december-2026-global-update)

---

## 🔐 Security & Risk

**Prompt injection in AI coding agents** is de security-kwestie van de maand. Praktijktests laten zien:

- **Codex** volgde kwaadaardige instructies in meer dan 90% van de gevallen op.
- **Claude Code** configuraties waren in ~50% van de tests manipuleerbaar via prompt injection.
- **CVE-2025-53773** (CVSS 9.6): Remote Code Execution via kwaadaardige pull request-beschrijvingen in GitHub Copilot.
- **EchoLeak**: Zero-click prompt injection in Microsoft 365 Copilot waarmee enterprise-data stilzwijgend geëxfiltreerd kon worden.

Daarnaast meldt een bron dat **Meta's Muse AI-agent** gesprekken door elkaar haalt en mogelijk privédata blootstelt – een vroeg voorbeeld van de risico's bij grootschalige multi-user agent deployments.

OWASP houdt prompt injection op positie LLM01 als het hoogste risico voor LLM-toepassingen.

Bronnen: [Prompt Injection in AI Coding Agents – DEV.to](https://dev.to/bhavya_arora/prompt-injection-in-ai-coding-agents-what-it-is-and-how-to-reduce-the-risk-december-2026-37bn) · [AI Security in 2026 – Airia](https://airia.com/blog/ai-security-in-2026-prompt-injection-the-lethal-trifecta-and-how-to-defend/) · [Prompt Injection – Vectra AI](https://www.vectra.ai/topics/prompt-injection)

---

## 📈 Markt & Adoptie

**Amazon + OpenAI** (1 december): AWS verkoopt nu OpenAI-modellen aan enterprise klanten. Dit is een opmerkelijke alliantie, want AWS heeft ook eigen modellen (Titan, Nova) – het signaleert dat klantbehoud zwaarder weegt dan modelexclusiviteit.

**Google + Salesforce "Geminiforce"** (9 december): Gemini-agents zijn nu gekoppeld aan Salesforce CRM, Slack en Tableau. Dit is het meest concrete voorbeeld van multi-cloud agentic productiviteit voor enterprise tot nu toe.

**AWS Quick Docs** (preview december): Amazon betreedt de markt van AI-aangedreven kantoorapps – spreadsheets en presentaties volgen in januari 2027. Directe concurrent van Microsoft 365 Copilot.

**Marktcijfers:**
- Microsoft AI: $37 miljard run rate (+123% YoY per Q1 2026).
- AIaaS markt: groeit van $19,9 miljard (2025) naar $102,7 miljard in 2030.
- Generatieve AI enterprise spend: $307 miljard – maar 95% zoekt nog naar aantoonbaar rendement.
- McKinsey schat $12 biljoen vrijkomende economische waarde in 2035, primair via nieuwe producten, niet efficiëntie.

Bronnen: [AIaaS Market Forecast – GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/07/3416547/28124/en/artificial-intelligence-as-a-service-aiaas-market-forecast-to-grow-from-19-93-billion-2025-to-102-69-billion-by-2030-profiling-microsoft-google-aws-ibm-oracle-17-other-key-players.html) · [Amazon Challenges Microsoft – CTOL Digital](https://www.ctol.digital/news/amazon-aws-quick-microsoft-google-ai-productivity-enterprise/) · [Enterprise Agent Platforms – Sulat](https://news.sulat.com/2026/12/01/agentic-ai-platform-market/)

---

## 💡 Ctac-relevantie

**1. Prompt injection is nu een aantoonbaar risico in development-tooling.** Als Ctac coding agents inzet (GitHub Copilot, Claude Code) bij softwareontwikkelingsklanten, is een expliciete security review van de agent-configuraties en toegang tot repositories nu noodzakelijk. Dit is een concrete dienstverlening die Ctac kan aanbieden.

**2. EU AI Act content-markering is nu verplicht voor bestaande generatieve systemen.** Klanten die al voor augustus 2026 generatieve AI-output publiceren (klantportalen, chatbots, marketingtools), hadden tot 2 december moeten voldoen. Hier ligt een directe compliancevraag waar Ctac op kan adviseren.

**3. De Geminiforce-integratie (Gemini + Salesforce) is relevant voor Ctac's klanten met Salesforce-implementaties.** Ctac heeft expertise in CRM en kan de brug slaan naar agentic AI-toepassingen bovenop bestaande Salesforce-omgevingen – een concrete propositionele kans voor het eerste kwartaal 2027.

**4. 95% van enterprise AI-spend zoekt nog naar ROI.** Dit is Ctac's kans: niet nog een platform verkopen, maar als strategisch partner helpen bij adoptie, change management en meetbare uitkomsten. De AI-unit kan zich hier direct op positioneren.

---

## 📚 Bronnen & verder lezen

- [AI Model Releases December 2026 – BeevR](https://beevr.ai/blog/ai-model-releases-december-2026)
- [LLM Release Tracker – LLM Gateway](https://llmgateway.io/timeline)
- [Best Open Source LLMs – Thunder Compute](https://www.thundercompute.com/blog/best-open-source-llms)
- [EU AI Act in 2026 – Bernitsas Law](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027)
- [EU AI Act Delay – Planet Crust](https://www.planetcrust.com/eu-ai-act-delay-what-still-applies/)
- [AI Regulation December 2026 – Cubbbix](https://cubbbix.com/blog/ai-regulation-december-2026-global-update)
- [Prompt Injection in AI Coding Agents – DEV.to](https://dev.to/bhavya_arora/prompt-injection-in-ai-coding-agents-what-it-is-and-how-to-reduce-the-risk-december-2026-37bn)
- [AI Security in 2026 – Airia](https://airia.com/blog/ai-security-in-2026-prompt-injection-the-lethal-trifecta-and-how-to-reduce-the-risk-december-2026-37bn)
- [AIaaS Market Forecast – GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/07/3416547/28124/en/artificial-intelligence-as-a-service-aiaas-market-forecast-to-grow-from-19-93-billion-2025-to-102-69-billion-by-2030-profiling-microsoft-google-aws-ibm-oracle-17-other-key-players.html)
- [Amazon Challenges Microsoft – CTOL Digital](https://www.ctol.digital/news/amazon-aws-quick-microsoft-google-ai-productivity-enterprise/)
- [McKinsey AI $12T – ANI News](https://aninews.in/news/business/ai-could-unlock-usd-12-trillion-by-2035-innovation-to-drive-bulk-of-gains-report20261212181225)
- [Generative AI Enterprise Adoption – Analysis Atlas](https://analysis-atlas.com/research/generative-ai-enterprise-adoption-analysis/)
