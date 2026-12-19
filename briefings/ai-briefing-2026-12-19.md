---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-19
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 19 december 2026

## 🔑 Highlights van de dag

- **Model-hausse einde jaar:** Trackers tellen 33–57 nieuwe AI-releases in december 2026 van meer dan 20 aanbieders. De meest concrete bevestigde releases zijn DeepSeek V4.1 Flash (14 dec) en Mistral 5 Flash/Nano (17 dec).
- **EU AI Act December-deadline verstreken:** De twee nieuwe artikel 5-verboden (NCII en CSAM-generatie) zijn per 2 december 2026 van kracht; Annex III hoog-risicoregels zijn uitgesteld naar december 2027.
- **Microsoft domineert enterprise:** Microsofts Copilot zit nu op 50.000+ organisaties (8× groei YoY); OpenAI's aandeel in enterprise AI-training halveerde van 88% naar 25% in één jaar.
- **Kritieke AI-beveiligingsfout actief misbruikt:** F5 AI Guardrails SSRF-kwetsbaarheid (CVE-2026-144435) staat op CISA KEV met een remediatie-deadline van 23 december – dat is aanstaande dinsdag.
- **Anthropic publiceert AI-biologie conjectures:** Honderden AI-gegenereerde hypothesen + $100M in onderzoekssubsidies; wetenschappelijk draagvlak is nog onduidelijk.

---

## 🧠 Technologie & Modellen

December 2026 is een uitbundig model-eindejaar: meerdere trackers tellen tientallen nieuwe releases, maar de hoeveelheid maakt betrouwbare vergelijking lastig. De meest feitelijk onderbouwde namen:

- **DeepSeek V4.1 Flash 1214** (14 dec) – snel, lichtgewicht, via DeepSeek API changelog bevestigd.
- **Mistral 5 Flash & Nano** (17 dec) – Mistral's nieuwste compacte modellen.
- **Gemini Helium** (Google) – beweert 40% minder output tokens dan zijn voorganger Hydrogen te gebruiken; interessant voor inference-kosten bij enterprise.
- **π1** (Physical Intelligence, 17 dec) – 8B-parameter multimodaal robot foundation model; een indicator dat embodied AI een volgende fase ingaat.
- **Anthropic Biology Conjectures** – Anthropic publiceerde AI-gegenereerde biologische hypothesen samen met $100M in onderzoekssubsidies. Deel van de wetenschappelijke gemeenschap reageert kritisch op de methodologie. Dit is geen productaankondiging, maar een positioneringsstap naar "science AI."

Nuchter beeld: de meeste "top model" claims van trackers zijn niet onafhankelijk geverifieerd. Houd primaire bronnen (model cards, officïele blogs) als referentiepunt aan.

**Bronnen:** [BenchLM](https://benchlm.ai/model-updates/releases/december-2026) · [DeepSeek changelog](https://llmgateway.io/timeline) · [AI News Dec 17](https://aiweekly.co/ai-news-today) · [Buildez AI blog](https://buildez.ai/blog/ai-new-model-december-2026-latest-developments)

---

## 🏛️ Governance & Ethiek

- **EU AI Act, artikel 5 (2 december):** De twee aangescherpte verboden zijn live – AI-systemen die niet-consensuele intieme afbeeldingen of kinderpornografisch materiaal genereren zijn nu verboden. De schareldatum voor machine-readable markering van oudstaande generatieve AI-systemen verstreek ook op 2 december.
- **Annex III uitgesteld:** Hoog-risicoregels (bijv. voor biometrie en kritieke infrastructuur) gaan nu pas per 2 december 2027 in. Dit geeft organisaties een jaar extra, maar ontslaat hen niet van de plicht nu beleid te bouwen.
- **Mogelijke EU-handhaving tegen OpenAI/Anthropic:** Bloomberg meldt onbevestigde signalen over formele proceedings vroeg 2027. Niets officieel, maar het past in het patroon van toenemende GPAI-toezichtsactiviteit vanuit het AI Office.
- **Google stopt AI agents op advertentieplatforms:** Vanaf januari 2027 geen autonome AI-agents of browsers meer toegestaan in Google Ads. Relevant voor marketing-automation use cases.

**Bronnen:** [BrightDefense EU AI Act](https://www.brightdefense.com/news/eu-ai-act-delay-keeps-2026-compliance-pressure/) · [Bernitsas Law analyse](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027) · [AI Governance Alerts](https://daviderinwilson.substack.com/p/ai-governance-alerts-2026-12-14)

---

## 🔐 Security & Risk

Dit is de meest urgente sectie van de dag:

- **CVE-2026-144435 (F5 AI Guardrails):** SSRF-kwetsbaarheid, 9 december gepubliceerd, op diezelfde dag op CISA KEV geplaatst omdat actief misbruik is bevestigd. **Remediatie-deadline: 23 december 2026.** Wie F5 AI Guardrails of AI Red Team gebruikt, moet dit prioriteren.
- **Malicious MCP-pakket:** Op 10 december werd `zotero-mcp-server` gekaapt via gestolen maintainer-credentials. Dit illustreert hoe supply chain-aanvallen ook de MCP-/agent-tooling-laag bereiken.
- **AI-Hulud worm:** Nieuwe variant verspreidde naar 400+ repositories via agent-configuratiebestanden en gecompromitteerde workflows – een warnsignaal voor teams die CI/CD met AI agents combineren.
- **Microsoft "sleeper agent" onderzoek:** Minder dan 10 neuronen aanpassen in een agentmodel is genoeg om een trigger-string-aanval mogelijk te maken. Academisch interessant, praktisch nog ver weg, maar een richting die beveiligingsbeleid voor fine-tuning vraagt.

**Bronnen:** [GitProtect AI-aanvallen dec 2026](https://gitprotect.io/blog/ai-cyberattacks-december-2026/) · [Adversa AI GenAI security](https://adversa.ai/blog/top-genai-security-resources-december-2026/) · [CISA (via CISO briefing)](https://labs.cloudsecurityalliance.org/research/alt-ciso-briefing-2026-12-11/)

---

## 📈 Markt & Adoptie

- **Microsoft neemt de lead:** Copilot groeit 8× YoY in seats, dagelijkse actieve gebruikers 5× YoY. Agent 365 telt >50 miljoen geregistreerde AI-agents. Microsoft positioneert zichzelf als de orchestration-laag, niet afhankelijk van één model.
- **OpenAI verliest trainingsmarktaandeel:** DataCamp-rapport (10 dec): OpenAI's aandeel in enterprise AI-training zakte van 88% naar 25% in één jaar; Claude en Copilot pikken het over.
- **Google onder druk:** Menlo Ventures schat Google's aandeel in enterprise LLM API-spend op 9% (was 21%). Partnerships met Salesforce lopen door, maar de centrale positie erodeert.
- **AWS heropent 2027 met clean AI strategy:** AWS re:Invent (1 dec) presenteerde Ergo, een open-weight codeermodel. Analyst: AWS heeft een coherenter verhaal dan begin 2026.

**Bronnen:** [DataCamp rapport](https://www.businesswire.com/news/home/20261210362623/en/2026-DataCamp-Platform-Report-OpenAIs-Share-of-Enterprise-AI-Training-More-Than-Halves-as-Microsoft-Copilot-Takes-the-Lead) · [Forbes AWS 2027 analyse](https://www.forbes.com/sites/janakirammsv/2026/12/14/aws-ends-2026-with-a-comeback-and-enters-2027-with-a-clean-ai-strategy/) · [Enterprise AI Signals dec 2026](https://uncoverai.com/signals/2026/december)

---

## 💡 Ctac-relevantie

**Direct actie vereist:** Als Ctac of klanten F5 AI Guardrails draaien, is de CISA-deadline van 23 december acuut – dit is aanstaande dinsdag. Inventariseer dit vandaag nog.

**MCP supply chain:** De zotero-mcp-server-aanval onderstreept dat agent-tooling (MCP-pakketten, workflows) dezelfde supply chain governance nodig heeft als reguliere softwareafhankelijkheden. Voor Ctac's AI-unit, die met klanten aan agent-architecturen werkt, is dit een punt om in proposities en security reviews mee te nemen.

**Microsoft als strategisch platform:** De 8× seat-groei van Copilot en de opkomst van Agent 365 bevestigen dat Microsoft de dominante enterprise AI-laag wordt. Voor Ctac's klanten (die veelal in het Microsoft-ecosysteem zitten) is dit bepalend voor de roadmap. Adviseer klanten nu al governance en orchestration-beleid op te bouwen voor AI-agents, want dat wordt het volgende knelpunt.

**EU AI Act operationaliseren:** De Annex III-uitstel tot december 2027 geeft lucht, maar klanten in hoog-risico sectoren (overheid, zorg, finance) moeten nu al beginnen met impactanalyses. Dit is een concrete propositiekans voor Ctac's AI-unit.

---

## 📚 Bronnen & verder lezen

- [BenchLM – December 2026 releases](https://benchlm.ai/model-updates/releases/december-2026)
- [EU AI Act enforcement dec 2026](https://www.brightdefense.com/news/eu-ai-act-delay-keeps-2026-compliance-pressure/)
- [Bernitsas Law – EU AI Act 2026 analyse](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027)
- [AI Governance Alerts week 50](https://daviderinwilson.substack.com/p/ai-governance-alerts-2026-12-14)
- [GitProtect – AI security december 2026](https://gitprotect.io/blog/ai-cyberattacks-december-2026/)
- [Adversa AI – GenAI security](https://adversa.ai/blog/top-genai-security-resources-december-2026/)
- [DataCamp Enterprise AI rapport](https://www.businesswire.com/news/home/20261210362623/en/2026-DataCamp-Platform-Report-OpenAIs-Share-of-Enterprise-AI-Training-More-Than-Halves-as-Microsoft-Copilot-Takes-the-Lead)
- [Forbes – AWS 2027 AI strategie](https://www.forbes.com/sites/janakirammsv/2026/12/14/aws-ends-2026-with-a-comeback-and-enters-2027-with-a-clean-ai-strategy/)
- [Anthropic CVD dashboard](https://red.anthropic.com/2026/cvd/)
