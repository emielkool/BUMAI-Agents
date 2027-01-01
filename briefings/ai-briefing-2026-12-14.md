---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-14
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 14 december 2026

## 🔑 Highlights van de dag

- **GPT-6.3 Astra is live** (OpenAI, 11 dec): nieuw flagship model met directe audio/video-ondersteuning en 'persistent reasoning' tot 24 uur. Sterker dan Gemini 4 Neon en Fable 5.2 op coding-benchmarks, tegen een fractie van de kosten.
- **EU verbiedt nudification-apps per 2 december**: eerste concrete handhavingsstap uit de AI Act, boetes tot €35M. Europese Commissie bereidt formele procedures voor tegen OpenAI en Anthropic.
- **UWV constateert reëel AI-baanverlies**: voor het eerst meetbaar minder werk in klantenservice, finance en reclame — niet meer hypothetisch.
- **AI-gestuurde cyberaanvallen nemen toe**: aanvallers gebruiken AI-agenten (ARTEX) om gecompromitteerde servers te exploiteren binnen uren na disclosure van een kritiek lek (NemesIIS).
- **Dutch AI Regulatory Sandbox geopend**: Nederlandse bedrijven kunnen t/m 31 januari 2027 instromen — kans voor Ctac en klanten.

---

## 🧠 Technologie & Modellen

**OpenAI GPT-6.3 Astra** (11 december) is de nieuwe top van OpenAI's modelaanbod. Het model verwerkt audio en video direct, heeft een experimentele 'persistent reasoning'-modus die tot 24 uur per taak kan doorwerken, en is beschikbaar via de Responses API. Veiligheidskaart: het bereikt de *Critical*-drempel voor cybersecurity-capaciteiten — wat betekent dat OpenAI het potentieel ziet voor autonome exploits. Dat is een expliciete waarschuwingsvlag naast een productaankondiging.

**Anthropic** stelde de pretraining van zijn volgende frontier-model met zes weken uit (aankondiging 1 december) om security-verbeteringen te prioriteren. In dezelfde week publiceerden OpenAI en Anthropic een gezamenlijke verklaring over kwetsbaarheden in cryptografische standaarden die onderzoekers bij beide bedrijven hadden gevonden.

**Google DeepMind** bracht CellGemma uit (open biologisch foundation model, 1 december) en Nano Banana 3 (precisie image-model, 8 december). De Gemini Agent for Workspace is nu wereldwijd beschikbaar voor bedrijven, inclusief integratie van Claude-modellen; OpenAI-modellen volgen in preview.

**Microsoft MAI**: Mustafa Suleyman kondigde op Build 2026 een eigen Microsoft AI-modelreeks (MAI) aan, onafhankelijk van OpenAI. De samenwerking voor Copilot en Azure AI loopt door, maar Microsoft positioneert zich als zelfstandige AGI-speler.

Bronnen: [OpenAI DevDay 2026 Recap](https://openai.com/index/devday-2026-recap/) · [buildez.ai overzicht dec 2026](https://buildez.ai/blog/ai-new-model-december-2026-breakthroughs) · [Mind & Machine Weekly 13 dec](https://mindandmachineweekly.substack.com/p/mind-and-machine-weekly-13-december)

---

## 🏛️ Governance & Ethiek

**EU AI Act – nudification-verbod** van kracht per 2 december 2026. Handhaving via nationale autoriteiten en het AI Office; boetes tot €35M of 7% van de wereldwijde jaaromzet. De Commissie heeft een openbare consultatie geopend over richtlijnen voor deze verboden (deadline 8 januari 2027).

**Formele procedures** tegen OpenAI en Anthropic worden verwacht nog in december of begin januari — Bloomberg meldt dat de Europese Commissie zich voorbereidt op de eerste grote GPAI-handhavingsacties.

**Dutch AI Regulatory Sandbox**: de AP en Rijksinspectie Digitale Infrastructuur hebben de sandbox officieel geopend. Organisaties kunnen AI-toepassingen in een gecontroleerde omgeving testen met begeleiding van toezichthouders. Aanmelden kan t/m 31 januari 2027.

**Autoriteit Persoonsgegevens** waarschuwt in haar zevende AI-rapport dat algoritmen en AI sociale ongelijkheid kunnen versterken, en vraagt het kabinet om een nationaal kennisprogramma voor AI-weerbaarheid.

**UWV-arbeidsmarktmonitor**: het UWV constateert voor het eerst meetbaar minder vraag naar medewerkers in klantenservice, financiële administratie en reclame. Geen aankondiging, maar echte arbeidsmarktdata.

Bronnen: [EU AI Act implementatietijdlijn](https://artificialintelligenceact.eu/implementation-timeline/) · [EC nudification-ban](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply) · [Dutch AI Regulatory Sandbox (Computable)](https://www.computable.nl/2026/12/10/kort-34-miljoen-voor-deftechbdrijf-livedrop-dutch-ai-regulatory-sandbox-geopend-en-meer/) · [AP-rapport (Computable)](https://www.computable.nl/2026/12/07/ai-dreigt-ongelijkheid-fors-te-vergroten-waarschuwt-ap/) · [UWV (NOS)](https://nos.nl/artikel/2642964-uwv-ziet-minder-werk-op-klantenservice-financiele-afdelingen-en-reclame-door-ai)

---

## 🔐 Security & Risk

**NemesIIS (CVE-2026-142748)**: een kritiek ASP.NET-lek werd vorige week gepatcht en binnen 24 uur al massaal uitgebuit. Aanvallers inzetten *ARTEX AI*-agenten om na initiële toegang automatisch machine keys en database credentials te zoeken op gecompromitteerde IIS-servers. Dit is een schoolvoorbeeld van AI-versnelde exploitation: het tijdvenster voor patching krimpt dramatisch.

**Microsoft ISP-aanval**: Microsoft documenteerde een AI-native intrusion waarbij drie servers van een internet service provider in dertien minuten werden gecompromitteerd. Toont de operationele snelheid waarmee offensieve AI kan bewegen.

**SneakPeek-exploit in Claude Code Desktop**: Noma Labs beschreef een exploit chain in de preview-pane van Claude Code Desktop die arbitraire bestandsleesbevoegdheden geeft via onbeperkte JavaScript-uitvoering. Relevant voor organisaties die Claude Code in hun ontwikkelomgeving gebruiken.

**Cryptografie-kwetsbaarheden**: OpenAI en Anthropic waarschuwden op 5 december voor zwakheden in cryptografische standaarden, gevonden door onderzoekers bij beide bedrijven. Ze noemen het "niet onmiddellijk dreigend" maar Anthropic heeft Claude-modellen al geblokkeerd voor onderzoek naar encryptiekwetsbaarheden.

Bronnen: [The Hacker News – NemesIIS](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html) · [The Hacker News – ISP-aanval](https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html) · [TechCrunch – Anthropic cryptografie](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/) · [TechCrunch – cryptokwetsbaarheden](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)

---

## 📈 Markt & Adoptie

**Microsoft** rapporteerde 19% omzetgroei in Q1 2027, gedreven door Azure en AI-diensten. Het bedrijf positioneert MAI-modellen als onafhankelijke basis voor toekomstige AI-producten — een strategische stap weg van volledige OpenAI-afhankelijkheid.

**Google Gemini Agent for Workspace** is nu wereldwijd beschikbaar voor enterprise, met opvallende feature: bedrijven kunnen ook Claude (Anthropic) en OpenAI-modellen inzetten binnen de Gemini-omgeving. Dit markeert een verschuiving naar model-agnostische enterprise-platforms.

**OpenAI vs. Google**: OpenAI's aandeel in enterprise LLM-gebruik daalde van 50% (2023) naar ~27% (eind 2025); Google stabiel op ~21%. GPT-6.3 Astra moet het tij keren in het segment voor professionele workloads.

**AI vervangt webontwikkelaar en tester**: vacaturedata op Computable toont daling in vraag naar front-end ontwikkelaars en testers, maar explosieve groei in security-specialisten. AI-skill wordt een basisverwachting, niet een onderscheidende eigenschap.

Bronnen: [CIO Dive – Microsoft/Google marktaandeel](https://www.ciodive.com/news/Microsoft-Google-booming-AI/873258/) · [VentureBeat – Gemini Agent](https://venturebeat.com/) · [Computable – AI vervangt webontwikkelaar](https://www.computable.nl/2026/12/03/ai-verdringt-webontwikkelaar-en-tester-vraag-naar-security-expert-explodeert/)

---

## 💡 Ctac-relevantie

**Drie directe aandachtspunten voor deze week:**

1. **Dutch AI Regulatory Sandbox** – Ctac kan klanten in gereguleerde sectoren (overheid, zorg, finance) actief wijzen op de mogelijkheid om AI-toepassingen te testen met toezichthouderbegeleiding. Dit is een concreet gespreksbeen voor accountmanagers vóór 31 januari 2027.

2. **UWV-data als klantgesprek** – De eerste empirische bevestiging van AI-baanverlies in klantenservice en finance geeft Ctac een sterk argument om klanten in deze sectoren te helpen met een gestructureerde AI-transitiestrategie (upskilling, procesherontwerp) in plaats van afwachten.

3. **Security-praktijk versterken** – De NemesIIS/ARTEX-combinatie en de SneakPeek-exploit in Claude Code illustreren dat AI-tools zelf aanvalsoppervlak worden. Voor klanten die Claude Code, Copilot of andere AI-codeertools inzetten, is een security-review van de tooling-stack nu urgent en verkoopbaar.

GPT-6.3 Astra's lagere kosten per taak ten opzichte van Fable zijn ook relevant voor klantproposities: de kostbarrière voor AI-assistentie in professionele workflows daalt verder.

---

## 📚 Bronnen & verder lezen

- [OpenAI GPT-6.3 Astra system card](https://deploymentsafety.openai.com/gpt-6-3-astra)
- [OpenAI DevDay 2026](https://openai.com/index/devday-2026-recap/)
- [EU AI Act implementatietijdlijn](https://artificialintelligenceact.eu/implementation-timeline/)
- [EC – verbod nudification-apps](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply)
- [Dutch AI Regulatory Sandbox (Computable)](https://www.computable.nl/2026/12/10/kort-34-miljoen-voor-deftechbdrijf-livedrop-dutch-ai-regulatory-sandbox-geopend-en-meer/)
- [AP-rapport ongelijkheid (Computable)](https://www.computable.nl/2026/12/07/ai-dreigt-ongelijkheid-fors-te-vergroten-waarschuwt-ap/)
- [UWV arbeidsmarkt AI (NOS)](https://nos.nl/artikel/2642964-uwv-ziet-minder-werk-op-klantenservice-financiele-afdelingen-en-reclame-door-ai)
- [NemesIIS + ARTEX AI (The Hacker News)](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html)
- [Microsoft ISP-aanval (The Hacker News)](https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html)
- [Anthropic cryptografie-verbod (TechCrunch)](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/)
- [OpenAI + Anthropic cryptokwetsbaarheden (TechCrunch)](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)
- [Microsoft + Google markt (CIO Dive)](https://www.ciodive.com/news/Microsoft-Google-booming-AI/873258/)
- [AI vervangt webontwikkelaar (Computable)](https://www.computable.nl/2026/12/03/ai-verdringt-webontwikkelaar-en-tester-vraag-naar-security-expert-explodeert/)
- [Top AI News week 41 (CampusX)](https://campusxblogs.substack.com/p/top-ai-news-of-the-week-41-december)
- [Mind & Machine Weekly 13 dec](https://mindandmachineweekly.substack.com/p/mind-and-machine-weekly-13-december)
