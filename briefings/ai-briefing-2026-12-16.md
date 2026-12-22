---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-16
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 16 december 2026

## 🔑 Highlights van de dag

- **GPT-6.3 Astra is live** – OpenAI's nieuwste vlaggenschip-model (uitgebracht 11 december) bereikt nu het volledige Codex/ChatGPT Work-platform én externe cloudaanbieders (AWS Bedrock, Google Vertex). Persistent reasoning tot 24 uur per taak is de meest opvallende innovatie.
- **Google's Workspace-agent integreert concurrenten** – Google's Gemini Agent for Workspace (9 december) laat beheerders nu Claude-modellen kiezen als backend; OpenAI-modellen volgen deze week. Strategisch interessant: Google koopt ecosysteem-loyaliteit in door open te spelen.
- **EU AI Act: nudificatieverbod van kracht, hoog-risico uitgesteld** – Per 2 december 2026 gelden nieuwe verboden voor non-consensueel intiem materiaal. Maar de hoog-risico verplichtingen (Bijlage III) zijn via de AI Omnibus uitgesteld naar december 2027 — geeft meer ademruimte voor implementatie.
- **Dutch AI Regulatory Sandbox geopend** – Organisaties kunnen nu juridische en technische AI-vragen voorleggen aan Nederlandse toezichthouders. Dit is een concrete kans voor early adopters.
- **Prompt injection in AI-agents: CVSS 9.6 bij GitHub Copilot** – Een kwetsbaarheid in pull request-beschrijvingen stelde aanvallers in staat remote code execution via Copilot te triggeren. Memory poisoning van AI-agents is het nieuwe aanvalsvlak.

## 🧠 Technologie & Modellen

**OpenAI GPT-6.3 Astra** (uitgebracht 11 december) is nu beschikbaar in de API, Codex, ChatGPT Work, Amazon Bedrock en Google Vertex AI. Nieuw: analyse van geüploade video's en audio, en persistent reasoning in de Responses API — de agent krijgt een doel en tot 24 uur per turn om tools te gebruiken en aanpakken te variëren. Dat is een serieuze stap richting autonome AI-agentworkflows. Er zijn ook healthcare-configuraties voor gekwalificeerde API-klanten, met een medisch zoekindex bij web search.

GPT-6.1 Terra en GPT-6.2 Astra zijn de directe voorgangers (oktober en november). GPT-5.6 Sol wordt op 23 december buiten gebruik gesteld.

In de open-source wereld laten benchmarks van december modellen zien als **DeepSeek V4.1 Flash, Kimi K3.1 Pro en Qwen4 35B-A3B**. De AI4Sci-Bench voor wetenschappelijke taken rapporteert een top pass@1-score van circa 25% — veelzeggend dat zelfs de beste modellen hier nog moeite mee hebben.

*Bronnen: [OpenAI News](https://openai.com/news/product-releases/), [OpenAI Changelog](https://developers.openai.com/api/docs/changelog), [Hugging Face Blog](https://huggingface.co/blog/daya-shankar/open-source-llm-models-to-run-locally)*

## 🏛️ Governance & Ethiek

**EU AI Act** kent vanaf 2 december twee nieuwe verboden: AI die non-consensueel intiem materiaal genereert of kinderpornografisch materiaal produceert (artikel 5). Boetes kunnen oplopen tot €35 miljoen of 7% van de wereldwijde jaaromzet. De Commissie heeft conceptrichtlijnen gepubliceerd voor feedback tot 8 januari 2027. De verplichtingen voor hoog-risico systemen (Bijlage III) zijn via de AI Omnibus uitgesteld naar december 2027; voor in producten geïntegreerde systemen zelfs naar augustus 2028.

**Nederland:** Op 10 december opende de **Dutch AI Regulatory Sandbox** — ontwikkelaars en organisaties kunnen hier juridische en technische vragen voorleggen aan toezichthouders. Tegelijkertijd waarschuwt de **Autoriteit Persoonsgegevens** in haar zevende AI-rapportage voor een tweedeling in de samenleving en roept op tot een nationaal AI-weerbaarheidsplan. Slechts vier op de tien organisaties heeft formeel AI-beleid.

Overheidsorganisaties moeten uiterlijk eind 2027 een eigen plan voor digitale autonomie hebben (routekaart 2026–2030). Het kabinet wil AI-chatbots grootschalig inzetten en zet in op 25.000 voltijds-banen minder bij de overheid.

*Bronnen: [EU AI Act tracker](https://artificialintelligenceact.eu/implementation-timeline/), [EC enforcement](https://digital-strategy.ec.europa.eu/en/policies/enforcement-ai-act), [Dutch AI Sandbox (Computable)](https://www.computable.nl/2026/12/10/kort-34-miljoen-voor-deftechbedrijf-livedrop-dutch-ai-regulatory-sandbox-geopend-en-meer/), [AP-waarschuwing](https://www.computable.nl/2026/12/07/ai-dreigt-ongelijkheid-fors-te-vergroten-waarschuwt-ap/), [NOS kabinetsvisie](https://nos.nl/artikel/2638296-kabinet-wil-meer-met-ai-maar-nederland-zal-afhankelijk-blijven)*

## 🔐 Security & Risk

Prompt injection staat voor het derde opeenvolgende jaar op **OWASP-positie 1** voor LLM-risico's. Recente, concrete kwetsbaarheden:

- **GitHub Copilot RCE (CVE-2025-53773, CVSS 9.6):** Hidden prompt injection in pull request-beschrijvingen stelde aanvallers in staat remote code execution te triggeren via Copilot. Direct relevant voor development-teams die Copilot inzetten.
- **EchoLeak (CVE-2025-32711):** Een tweede grote kwetsbaarheid in AI-coding tools.
- **Memory poisoning:** TechRadar (15 december) signaleert een opkomend aanvalsvlak bij customer-service en decision-support agents: het vergiftigen van het geheugen van langlopende agents zodat ze structureel verkeerd beslissen.

Conclusie: wie AI-agenten inzet in productiesystemen moet geheugen en taakopdrachten als security boundaries beschouwen, niet als vertrouwde invoer.

*Bronnen: [Vectra/TechRadar prompt injection overzicht](https://www.techradar.com/pro/how-to-defend-ai-agents-against-prompt-based-attacks), [Sentinelone AI risks 2026](https://www.sentinelone.com/cybersecurity-101/data-and-ai/ai-security-risks/), [DEV.to Copilot injection](https://dev.to/nlocoding/ai-coding-assistants-prompt-injection-attacks-2026-security-outlook-58di)*

## 📈 Markt & Adoptie

**Google** heeft het sterkste kwartaal in enterprise AI: Gemini Agent for Workspace (9 december) integreert nu Claude- én OpenAI-modellen als switchable backend. Gartner plaatst Google bovenaan bij agentic AI, cybersecurity en data governance; Microsoft leidt bij AI professional services en engineering tooling.

Opmerkelijk: **enterprise AI-spending** laat een verrassende verdeling zien (Ramp-data, augustus 2026 onder mid-market bedrijven): Anthropic 43,5%, OpenAI 39,7%, Google slechts ~6%. Google's dominantie zit vooral bij grote strategische deals die Ramp niet meet.

**OpenAI** heeft 3 miljoen zakelijke gebruikers bereikt en lanceert workplace-tools om direct met Microsoft te concurreren. Microsoft rapporteerde in Q3 FY2026 een AI-omzet van $37 miljard op jaarbasis (+123% year-over-year).

*Bronnen: [VentureBeat Gemini Workspace agent](https://venturebeat.com/orchestration/google-launches-its-gemini-agent-for-workspace-with-support-for-anthropic-openai-and-new-minis-for-individual-employees), [CIO Dive Google leads](https://www.ciodive.com/news/google-leads-integrated-ai-providers-gartner/885961/), [VentureBeat OpenAI 3M users](https://venturebeat.com/ai/openai-hits-3m-business-users-and-launches-workplace-tools-to-take-on-microsoft), [CIO Dive Microsoft earnings](https://www.ciodive.com/news/microsoft-earnings-Q3-2026/819009/)*

## 💡 Ctac-relevantie

**Dutch AI Regulatory Sandbox** is een directe kans: Ctac kan klanten in overheid, zorg en finance begeleiden bij het voorleggen van use cases aan toezichthouders — dit is precies het soort juridisch-technische grensgebied waar een consultancypartner waarde toevoegt.

**Persistent reasoning in Astra (24 uur per taak)** maakt autonome agentic workflows realistischer. Voor Ctac's AI-unit betekent dit dat klantprojecten rondom langlopende automatiseringstaken (vergunningsprocessen, complexe analyses) nu een reëlere modellaag hebben. Dit is iets voor de technische roadmap van Eloy's kant.

**Security-implicaties van AI-coding tools** zijn urgent: als Ctac-teams GitHub Copilot of vergelijkbare tools gebruiken in klantprojecten, moeten PR-review processen rekening houden met prompt injection via beschrijvingen (CVE-2025-53773). Dit verdient een korte interne security-check.

**EU AI Act hoog-risico uitstel** (tot december 2027) geeft klanten meer tijd, maar ook een risico: te weinig urgentie. Ctac kan nu proactief compliance-trajectorieën aanbieden voor klanten die in 2027 compliant moeten zijn — planning is nu het juiste moment.

## 📚 Bronnen & verder lezen

- [OpenAI GPT-6.3 Astra release notes](https://openai.com/news/product-releases/)
- [OpenAI API Changelog](https://developers.openai.com/api/docs/changelog)
- [EU AI Act implementatietijdlijn](https://artificialintelligenceact.eu/implementation-timeline/)
- [EC AI Act enforcement framework](https://digital-strategy.ec.europa.eu/en/policies/enforcement-ai-act)
- [EC consultatie nudificatie-richtlijnen](https://digital-strategy.ec.europa.eu/en/consultations/consultation-draft-guidelines-prohibited-practices-ai-systems-generating-non-consensual-intimate)
- [Dutch AI Regulatory Sandbox (Computable)](https://www.computable.nl/2026/12/10/kort-34-miljoen-voor-deftechbedrijf-livedrop-dutch-ai-regulatory-sandbox-geopend-en-meer/)
- [AP waarschuwt voor AI-ongelijkheid](https://www.computable.nl/2026/12/07/ai-dreigt-ongelijkheid-fors-te-vergroten-waarschuwt-ap/)
- [NOS: Kabinet wil meer met AI](https://nos.nl/artikel/2638296-kabinet-wil-meer-met-ai-maar-nederland-zal-afhankelijk-blijven)
- [Computable: Overheid moet plan digitale autonomie hebben eind 2027](https://www.computable.nl/2026/12/14/overheid-moet-eind-2027-plan-voor-digitale-autonomie-hebben/)
- [VentureBeat: Google Gemini Agent for Workspace](https://venturebeat.com/orchestration/google-launches-its-gemini-agent-for-workspace-with-support-for-anthropic-openai-and-new-minis-for-individual-employees)
- [CIO Dive: Google leads integrated AI providers (Gartner)](https://www.ciodive.com/news/google-leads-integrated-ai-providers-gartner/885961/)
- [VentureBeat: OpenAI hits 3M business users](https://venturebeat.com/ai/openai-hits-3m-business-users-and-launches-workplace-tools-to-take-on-microsoft)
- [TechRadar: AI agents en prompt-based attacks](https://www.techradar.com/pro/how-to-defend-ai-agents-against-prompt-based-attacks)
- [SentinelOne: AI Security Risks 2026](https://www.sentinelone.com/cybersecurity-101/data-and-ai/ai-security-risks/)
- [Hugging Face: Best open source LLMs 2026](https://huggingface.co/blog/daya-shankar/open-source-llm-models-to-run-locally)
