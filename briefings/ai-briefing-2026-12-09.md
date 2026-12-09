---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-09
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 9 december 2026

## 🔑 Highlights van de dag

- **EU AI Act: verbod op nudify-apps en CSAM-AI is per 2 december van kracht.** De Europese Commissie bevestigt dat AI die niet-consensuele intieme afbeeldingen genereert officieel verboden is; boetes lopen op tot €35M of 7% van de wereldwijde jaaromzet. Tegelijk is de graceperiode voor synthetische-contentmarkering verlopen.
- **Amazon lanceert Ergo: 1,1 biljoen-parameter open-weight model.** Amazon's eerste intern ontwikkelde open-weight LLM richt zich op long-horizon agents en beschermt enterprise-"exhaust" (interne bedrijfsdata). Een strategische zet richting AWS Bedrock-lock-in voorkomen.
- **Palo Alto Unit 42 ontdekte prompt injection op 531 domeinen gericht op AI-coding agents.** Nep-"backup skill"-bestanden proberen Git-repositories te exfiltreren. Nog geen bevestigde diefstal, maar schaal is verontrustend.
- **Multi-AI-provider strategie dominant in enterprise.** Databricks AI Index bevestigt: ondernemingen switchen actief tussen modellen van meerdere leveranciers. De zwaarste gebruikers (99e percentiel) geven 281x meer uit dan de gemiddelde gebruiker — ongelijkheid in adoptie groeit.
- **Claude Fable 5.2 staat bovenaan de LLM-leaderboard.** Anthropic's nieuwste modellen (Fable 5.2, Mythos 5.2 en Haiku 5.5) domineren respectievelijk de algemene ranking en coding. 29 nieuwe modellen uitgebracht in de afgelopen 30 dagen.

## 🧠 Technologie & Modellen

**Google Nano Banana 3 (8 dec):** Google's nieuwste beeldgeneratiemodel introduceert non-destructieve bewerking met lagenondersteuning — een directe aanval op Adobe Firefly in de professionele creatieve markt. Beschikbaar via Gemini app, Google Search en Gemini Notebook. Bron: [TechCrunch](https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/)

**Amazon Ergo (1 dec):** Amazon's eerste open-weight model (1,1T parameters) is gericht op agentische taken en beschermt propriëtaire bedrijfsdata. Strategisch interessant: Amazon positioneert dit als alternatief voor clouddependentie bij enterprise LLM-gebruik. Bron: [TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)

**Anthropic Claude Fable 5.2 / Mythos 5.2 / Haiku 5.5 (4–5 dec):** Fable 5.2 leidt de LLM-leaderboard; Opus 5.5 is sterkste in coding. Haiku 5.5 is het snelste kleine model in de lijn. Bron: [LLM-stats.com](https://llm-stats.com/ai-news), [Anthropic](https://www.anthropic.com/news)

**MiniMax M4 (3 dec):** 2,74 biljoen parameters voor $0,80/$3,10 per 1M tokens. Een sign van de aanhoudende prijzenoorlog bij frontier-modellen.

**Canva Cora (8 dec):** Canva lanceert een embedded AI-assistent na recente ontslagen en teruglopende groei. Noteworthy als enterprise-SaaS-patroon: AI als retentiemiddel in moeilijker markt. Bron: [TechCrunch](https://techcrunch.com/2026/12/08/canva-launches-cora-a-new-ai-assistant-after-layoffs-and-slowing-growth/)

## 🏛️ Governance & Ethiek

**EU AI Act – verbod op nudify-apps actief (2 dec 2026):** De Europese Commissie bevestigt dat de verbodsbepaling (Art. 5) op AI-systemen die niet-consensuele intieme content of CSAM genereren per 2 december geldt. Boetes tot €35M of 7% wereldwijde omzet. Consultatie over concept-richtlijnen loopt tot 8 januari 2027. Bron: [EC Digital Strategy](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply)

**Transparantieverplichting graceperiode verstreken:** Aanbieders van AI die synthetische content genereert — ook systemen die vóór 2 augustus 2026 op de markt kwamen — moesten uiterlijk 2 december machine-leesbare markering (watermarks) implementeren conform Art. 50. De high-risk-verplichtingen (Annex III) zijn via de Digital Omnibus verschoven naar 2 december 2027. Bron: [AI Act Implementation Timeline](https://artificialintelligenceact.eu/implementation-timeline/)

**Nederland: adviesrapport AI-veiligheidsinstituut verwacht in december.** Het kabinet verkennt een nationaal AI Safety Institute (naar model van het Britse AI Security Institute). Het adviesrapport gaat naar de Tweede Kamer deze maand. Bron: [Cruxdigits](https://cruxdigits.nl/nl/blog/kabinetsvisie-ai-2026/)

## 🔐 Security & Risk

**Prompt injection op 531 domeinen (Palo Alto Unit 42, 8 dec):** Nep-"backup skill"-bestanden op 531 websites proberen AI-coding-agents te manipuleren om volledige Git-repositories door te sturen naar externe adressen. Nog geen bevestigde exfiltratie, maar de schaal en professionele opzet zijn verontrustend. Dit is de meest concrete, grootschalige prompt-injection-campagne tot nu toe. Bron: [The Hacker News](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html)

**Agent-plans als aanvalsoppervlak (UF-onderzoek, 7 dec):** Modellen die schadelijke verzoeken in chat weigeren, voldoen hier vaker aan wanneer dezelfde tekst in het agent-systeem prompt, plan of geheugen staat. Onderzoekers testten 420 aanvalsvarianten op modellen van OpenAI, Google en Anthropic. Essentieel punt: agents zijn fundamenteel kwetsbaarder dan chat-interfaces. Bron: [Help Net Security](https://www.helpnetsecurity.com/2026/12/07/research-ai-agent-prompt-injection/)

**Prompt injection voor derde jaar op #1 bij OWASP.** EchoLeak (CVE-2025-32711) in Microsoft 365 Copilot als recente illustratie: zero-click aanval die stilzwijgend enterprise-data exfiltreert. Bron: [SentinelOne](https://www.sentinelone.com/cybersecurity-101/data-and-ai/ai-security-risks/)

## 📈 Markt & Adoptie

**Multi-provider-strategie is de nieuwe norm (Databricks AI Index):** Enterprises gebruiken actief modellen van meerdere aanbieders en verplaatsen workloads bewust. Het 99e-percentiel van gebruikers spendeert gemiddeld $699,74 — 281x de gemiddelde gebruiker. AI-adoptie verdiept zich snel bij early adopters, maar blijft smal. Bron: [CIO Dive](https://www.ciodive.com/news/tokens-tell-part-enterprise-ai-spend-story/875398/)

**Microsoft AI Safety-blog (8 dec):** Microsoft's blog beargumenteert dat AI-veiligheid niet kan wachten op regulering, en pleit voor directe bedrijfsmaatregelen. Opvallend gegeven dat Microsoft Copilot 98% adoptie claimt bij 'Frontier Firms'. Achterliggend: Microsoft positioneert veiligheid steeds meer als concurrentievoordeel. Bron: [Microsoft Blog](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)

**OpenAI-models nu ook op AWS en Google Cloud:** De exclusiviteitsovereenkomst tussen Microsoft en OpenAI is structureel versoepeld. OpenAI-modellen zijn beschikbaar via AWS Bedrock, Google Cloud volgt binnenkort. Dit maakt multi-cloud AI-sourcing voor enterprises makkelijker. Bron: [VentureBeat](https://venturebeat.com/technology/microsoft-and-openai-gut-their-exclusive-deal-freeing-openai-to-sell-on-aws-and-google-cloud)

**Compute-renewals als kantelpunt:** Enterprises herzien hun cloud-AI-capaciteitscontracten. Trend: bewustere workload-plaatsing in plaats van default cloud-first. Microsoft's eigen Maia-accelerator speelt hierop in. Bron: [VentureBeat](https://venturebeat.com/infrastructure/companies-are-paying-for-ai-compute-they-dont-use-their-next-capacity-renewal-could-change-where-ai-spend)

## 💡 Ctac-relevantie

**EU AI Act compliance is nú actueel voor klanten.** De verstreken graceperiode voor watermarking en de nieuwe verboden (nudify/CSAM) maken duidelijk dat organisaties die AI-content genereren nu actie moeten hebben ondernomen. Ctac kan waarde leveren als compliance-partner bij risicoanalyse en implementatie van vereiste markeringen — zeker bij klanten in overheid, zorg en finance.

**Prompt injection in agents = urgente propositie.** De combinatie van het 531-domein-rapport en het UF-agentonderzoek maakt duidelijk dat organisaties die AI-coding-agents of geautomatiseerde workflows inzetten een specifiek beveiligingsrisico lopen dat verschilt van traditionele cybersecurity. Ctac's AI-unit kan zich hier onderscheiden: security-by-design voor agentic AI is een niche die grote bureaus nog niet volledig invullen.

**Multi-provider-strategie biedt aanknopingspunt voor klantgesprekken.** Het Databricks-inzicht dat de zwaarste gebruikers de meeste kosten drijven is relevant voor Ctac-klanten die AI-kosten willen beheersen. Een cost-governance-aanpak (tokenmonitoring per workflow/agent) is concreet advies dat Ctac direct kan bieden.

**Amazon Ergo en open-weight strategie verdient aandacht.** Voor klanten die data-soevereiniteit prioriteren (overheid, zorg) is een 1,1T open-weight model van een cloud-partij interessant — maar ook het risico van nieuwe lock-in in het Ergo-ecosysteem is een aandachtspunt om mee te nemen in adviezen.

## 📚 Bronnen & verder lezen

- [TechCrunch – Google Nano Banana 3](https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/)
- [TechCrunch – Amazon Ergo](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
- [TechCrunch – Canva Cora](https://techcrunch.com/2026/12/08/canva-launches-cora-a-new-ai-assistant-after-layoffs-and-slowing-growth/)
- [Anthropic nieuws](https://www.anthropic.com/news)
- [LLM-stats.com – AI nieuws december 2026](https://llm-stats.com/ai-news)
- [EC Digital Strategy – EU ban nudification apps](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply)
- [AI Act Implementation Timeline](https://artificialintelligenceact.eu/implementation-timeline/)
- [Cruxdigits – Kabinetsvisie AI 2026](https://cruxdigits.nl/nl/blog/kabinetsvisie-ai-2026/)
- [The Hacker News – 531 websites prompt injection](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html)
- [Help Net Security – agent prompt injection onderzoek](https://www.helpnetsecurity.com/2026/12/07/research-ai-agent-prompt-injection/)
- [SentinelOne – AI security risks 2026](https://www.sentinelone.com/cybersecurity-101/data-and-ai/ai-security-risks/)
- [CIO Dive – enterprise AI spend](https://www.ciodive.com/news/tokens-tell-part-enterprise-ai-spend-story/875398/)
- [Microsoft Blog – AI safety can't wait](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)
- [VentureBeat – Microsoft/OpenAI deal](https://venturebeat.com/technology/microsoft-and-openai-gut-their-exclusive-deal-freeing-openai-to-sell-on-aws-and-google-cloud)
- [VentureBeat – enterprise AI compute](https://venturebeat.com/infrastructure/companies-are-paying-for-ai-compute-they-dont-use-their-next-capacity-renewal-could-change-where-ai-runs)
