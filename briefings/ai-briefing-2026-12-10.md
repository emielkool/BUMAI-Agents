---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-10
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 10 december 2026

## 🔑 Highlights van de dag

- **Google lanceert Gemini Agent for Workspace** met multi-vendor support: bedrijven kunnen nu naast Google's eigen modellen ook Claude (Anthropic) en binnenkort OpenAI-modellen inzetten. Agents krijgen eigen e-mailadressen en agenda's – de lijn met menselijke medewerkers vervaagt verder.
- **EU AI Act deadline 2 december gepasseerd**: synthetische content moet nu machine-readable gemarkeerd zijn, nudification-bans zijn van kracht, maar high-risk AI-regels zijn uitgesteld naar 2027/2028.
- **Cryptografie onder druk**: OpenAI en Anthropic ontdekten wiskundige zwakheden in gangbare internetcryptografie bij het testen van (nog niet uitgebrachte) modellen. NSA en CISA dringen aan op versnelde post-quantum adoptie.
- **Agentic AI-kloof**: 54% van enterprise-bedrijven deployt actief AI-agents (KPMG), maar slechts 17% heeft ze daadwerkelijk in productie (Gartner). Governance is de bottleneck.

## 🧠 Technologie & Modellen

**Google Gemini 4 Live** biedt real-time spraakvertaling in 70+ talen via Translate, Meet en de Gemini Live API. De grotere aankondiging is de **Gemini Agent for Workspace** (9 december): een enterprise-agent die Claude Opus/Sonnet 5.5 en binnenkort OpenAI-modellen ondersteunt naast Google's eigen modellen. Agents kunnen straks een eigen e-mailadres en agenda krijgen. Dit positioneert Google Cloud als het neutrale multi-model enterprise-platform. Bron: [VentureBeat](https://venturebeat.com/orchestration/google-launches-its-gemini-agent-for-workspace-with-support-for-anthropic-openai-and-new-minis-for-individual-employees)

**Open-source wint terrein**: Alibaba's **Qwen4-35B-A3B** combineert tekst, beeld en video met een 1-miljoen-token context. AI2's **Molmo 3** (4B/8B) is volledig open: weights, trainingsdata én code. Amazon Ergo (1 dec) en MiniMax M4 (3 dec) zijn ook uitgebracht, maar benchmarks ontbreken nog. Bron: [AI Model Release Tracker](https://opper.ai/model-releases)

## 🏛️ Governance & Ethiek

De **EU AI Act-deadline van 2 december** is gepasseerd met gemengd resultaat. Verplichte marking van synthetische output (Art. 50) geldt nu; de nudification-ban is van kracht. Maar: high-risk AI-regels (Annex III) zijn uitgesteld naar **december 2027** en Annex I naar **augustus 2028**. Praktisch krijgen de meeste enterprise-toepassingen extra tijd – maar technische standaarden voor Art. 50-marking zijn nog niet af, wat handhaving bemoeilijkt. Bron: [Bernitsas Law](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027)

**Microsoft vraagt het Congres** om een AI-veiligheidswet die gevaarlijke modelreleases kan tegenhouden – opmerkelijk voor een frontier-modelspeler zelf. Bron: [Microsoft Blog](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)

## 🔐 Security & Risk

**Cryptografie-risico**: OpenAI en Anthropic rapporteren dat hun modellen wiskundige zwakheden hebben ontdekt in gangbare internetcryptografie. NSA, CISA en het White House ONCD roepen op tot versnelde post-quantum migratie. Geen actieve exploits bekend, maar de drempel voor cryptanalyse daalt. Bron: [AI Weekly – AI Security Fall 2026](https://aiweekly.co/recap/ai-security-fall-2026)

**AI coding agents lekken secrets**: Van 2.504 openbare GitHub-repositories met AI-codingtool exports bevatten 255 repositories samen 708 secrets – waarvan ~200 vermoedelijk nog actief zijn. Bovendien kan een remote dienst via één permission-prompt de beveiligingsregel van Claude Code omzeilen. Kritisch risico voor teams zonder AI-governance. Bron: [Adversa AI](https://adversa.ai/blog/top-ai-coding-agent-security-resources-december-2026/)

**FBI waarschuwt** dat autonome AI-agents worden ingezet voor aanvallen op overheidsinfrastructuur; Zwitserland bevestigt vijf gevallen.

## 📈 Markt & Adoptie

**Google Cloud** consolideert zijn agent-platform met multi-vendor support – een directe aanval op Microsoft Copilot. **Salesforce Agentforce** heeft $540 miljoen ARR bereikt in minder dan twee jaar, wat bevestigt dat agentic AI de CRM-markt fundamenteel herschrijft. Bron: [Enterprise AI Signals](https://uncoverai.com/signals/2026/december)

**Marktsentiment**: Nvidia-koers daalde bijna 9% (Nasdaq -2%) door twijfels over AI-capex. De vraag of infrastructuurinvesteringen op termijn renderen wint aan kracht. Bron: [AI News Today](https://arrow-ai.us/blog/ai-news-december-2026/)

**Adoptiecijfers**: 54% deployt actief agents (KPMG Q1 2026), slechts 17% heeft ze in productie (Gartner). Slechts 21% heeft een mature governance-model (Deloitte). Bron: [Accelirate](https://www.accelirate.com/agentic-ai-statistics-2026/)

## 💡 Ctac-relevantie

**Google Gemini Agent for Workspace is een directe kans.** Klanten in Google Workspace kunnen nu enterprise-agents uitrollen met Claude of OpenAI als backbone – zonder vendor lock-in. Ctac kan dit implementeren en beheren: precies het platform-gedreven servicemodel dat jullie aan het opbouwen zijn.

**Security is dé propositie voor agentic AI.** De bevindingen rond secrets-lekken en cryptografie-risico's maken duidelijk: bedrijven deployen agents zonder governance en lopen reëel risico. Een "AI Agent Security Baseline"-dienst (audit + richtlijnen + tooling) zou nu markt vinden, zeker bij klanten in finance en overheid.

**EU AI Act-uitstel geeft ruimte, maar klanten beginnen te vragen.** De 2027/2028-deadlines voor high-risk AI creëren een compliance-roadmap-behoefte. Ctac kan zich nu al positioneren als gids voor gereguleerde sectoren – dat is strategischer dan wachten tot de deadlines dichterbij komen.

## 📚 Bronnen & verder lezen

- [VentureBeat – Google Gemini Agent for Workspace](https://venturebeat.com/orchestration/google-launches-its-gemini-agent-for-workspace-with-support-for-anthropic-openai-and-new-minis-for-individual-employees)
- [Bernitsas Law – EU AI Act 2026 Review](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027)
- [CASRAI – EU AI Act 2 december deadline](https://casrai.org/news/eu-ai-act-december-2-article-50-synthetic-content-marking-deadline-2026)
- [Microsoft Blog – AI Safety Can't Wait](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)
- [AI Weekly – AI Security Fall 2026](https://aiweekly.co/recap/ai-security-fall-2026)
- [Adversa AI – AI Coding Agent Vulnerabilities](https://adversa.ai/blog/top-ai-coding-agent-security-resources-december-2026/)
- [Accelirate – Agentic AI Statistics 2026](https://www.accelirate.com/agentic-ai-statistics-2026/)
- [Opper AI – Model Release Tracker](https://opper.ai/model-releases)
- [AI News Today – December 2026](https://arrow-ai.us/blog/ai-news-december-2026/)
