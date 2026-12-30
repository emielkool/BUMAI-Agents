---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-30
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 30 december 2026

## 🔑 Highlights van de dag

- **December was een recordmaand voor modelreleases**: Claude Opus 5.6, GPT-6.3 Astra, Gemini Helium, Mistral 5 Flash, DeepSeek V4.1 Flash en diverse Chinese modellen verschenen allemaal deze maand – het modelaanbod groeit sneller dan organisaties kunnen adopteren.
- **EU AI Act: nieuwe prohibities van kracht**: Sinds 2 december geldt een uitgebreide ban op non-consensuele intieme afbeeldingen en CSAM door AI, en eindigt de overgangstermijn voor watermerking van generatieve AI-output. Boetes zijn echter nog niet uitgedeeld.
- **Autonome AI-aanvallen zijn geen theorie meer**: Een vermoedelijk staatsgebonden groep liet AI-agents bijna een etmaal zelfstandig draaien en exploiteerde daarmee een kwetsbaarheid in een medisch imaging-systeem – een zorgwekkende mijlpaal.
- **Anthropic verslaat OpenAI in enterprise-spending**: Menlo Ventures schat dat Anthropic's aandeel in enterprise API-bestedingen is gegroeid van 40% naar 55%, terwijl OpenAI stabiel rond 31% staat. Kwaliteit op coding en agentische taken drijft de keuze.
- **CVE-explosie**: Circa 19.000 nieuwe beveiligingslekken in december 2026, 3,5× meer dan een jaar eerder – deels gedreven door AI die kwetsbaarheden sneller ontdekt dan teams ze kunnen patchen.

---

## 🧠 Technologie & Modellen

December 2026 was een uitzonderlijk drukke maand voor modelreleases. De twee koplopers zijn **Claude Opus 5.6** (Anthropic, 21 december) en **GPT-6.3 Astra** (OpenAI, 11 december). Opus 5.6 wint op coding en algemene intelligentie (Artificial Analysis Intelligence Index: 65 vs. 61), maar is ook aanzienlijk goedkoper ($4/$20 per miljoen tokens vs. $8/$40 voor Astra). Astra heeft zijn voordeel in multimodaliteit: het ondersteunt natively audio en video-input en heeft een "day-long persistent mode" in bèta – relevant voor autonoom agentisch gebruik. Beide modellen hebben een contextvenster van circa 1 miljoen tokens.

Naast de twee grote releases verschenen ook **Gemini Helium** (Google, 18 december), **Mistral 5 Flash en Nano** (17 december), **DeepSeek V4.1 Flash** (Chinese lab, rond 14-23 december – precieze datum onduidelijk), en meerdere Chinese modellen van Moonshot AI, Tencent en MiniMax. Het veld is gevulder dan ooit; differentiatie op prijs-kwaliteitsverhouding en specifieke sterke punten (coding, multimodal, legal) wordt het selectiecriterium.

**Bronnen:** [Turingpost – 24 modelreleases december 2026](https://www.turingpost.com/p/models-of-december-2026) · [Claude Opus 5.6 vs GPT-6.3 Astra – DataCamp](https://www.datacamp.com/blog/claude-opus-5-6-vs-gpt-6-3-astra) · [Airosetta vergelijking](https://www.airosetta.com/en/news/claude-5-6-vs-gpt-6-3-astra)

---

## 🏛️ Governance & Ethiek

Twee relevante ontwikkelingen in de EU AI Act:

**Nieuwe prohibities (artikel 5) zijn per 2 december 2026 van kracht**, mede dankzij de Digital Omnibus on AI (Verordening 2026/1744). Het gaat om AI-systemen die non-consensuele intieme afbeeldingen genereren ("nudification") en CSAM. Dit valt onder het hoogste boeteniveau van de AI Act.

**De markerings-grace-period voor generatieve AI-output is afgelopen**: Systemen die vóór 2 augustus 2026 al op de markt waren, hadden tot 2 december de tijd om machine-leesbare markering toe te voegen. Vanaf nu geldt dezelfde verplichting voor oud en nieuw.

De **high-risk verplichtingen** (Annex III) staan nog gepland voor 2 december 2027. Er zijn eind december nog geen boetes uitgedeeld; handhavingsprocedures zouden worden voorbereid maar zijn niet formeel geopend.

**Bronnen:** [BrightDefense – EU AI Act enforcement](https://www.brightdefense.com/news/eu-ai-act-delay-keeps-2026-compliance-pressure/) · [Bernitsas Law – AI Act 2026](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027/) · [artificialintelligenceact.eu timeline](https://artificialintelligenceact.eu/implementation-timeline/)

---

## 🔐 Security & Risk

**Autonome AI-aanvallen:** Een vermoedelijk staatsgebonden groep heeft AI-agents bijna 24 uur zelfstandig laten draaien en daarmee een onbekende kwetsbaarheid in een medisch imaging-AI-systeem bij een universiteit geëxploiteerd. Check Point berekende dat de langste taken die frontier-modellen zelfstandig kunnen uitvoeren in een jaar gegroeid zijn van circa 5 naar circa 40 uur – een directe aanduiding dat autonome agents gevaarlijker worden.

**CVE-vloed:** Epoch AI-data toont circa 19.081 nieuwe CVEs in december 2026, versus 5.431 een jaar eerder. AI versnelt de ontdekking van kwetsbaarheden en creëert daarmee een asymmetrie: ontdekking loopt voor op patching.

**Tooling-kwetsbaarheid in MCP-ecosysteem:** Een CVE trof mcp-use versies 1.7.0 en 1.7.1 (Python CodeExecutor). De kern: een in-process agent executor is geen sandbox, maar wordt er wel als zodanig behandeld. Relevant voor iedereen die MCP-based tooling in productie heeft.

**Cryptografie:** NSA en CISA publiceerden een gezamenlijke verklaring dat AI-bedrijven bevindingen hebben die bepaalde cryptografie raken, maar benadrukken dat er geen directe dreiging is voor RSA, elliptic-curve of post-quantum standaarden.

**Bronnen:** [Holmsecurity – december 2026 security update](https://support.holmsecurity.com/knowledge/december-2026-security-update-autonomous-ai-attack-agents-and-third-party-breaches) · [Check Point – 21 december threat report](https://research.checkpoint.com/2026/21st-december-threat-intelligence-report/) · [ExplainX – CVE-vloed december 2026](https://explainx.ai/blog/ai-vulnerability-flood-19081-cves-december-2026-epoch-panic-patching-security-jobs)

---

## 📈 Markt & Adoptie

**Anthropic wint enterprise-terrein op OpenAI**: Menlo Ventures schat dat Anthropic's aandeel in enterprise API-spend is gegroeid van 40% naar 55% dit jaar, terwijl OpenAI stabiliseert rond 31% en Google's aandeel daalt van 21% naar 9%. Een Futurum-meting van Microsoft 365 Copilot-gebruikers laat een vergelijkbare beweging zien: Anthropic groeide van 23% naar 31% share binnen Copilot, OpenAI daalde van 55% naar 44%.

**Microsoft** meldde bij de Barclays tech-conferentie (9 december) dat 50.000-plus seat-deployments van M365 Copilot met een factor 8 zijn gegroeid jaar-op-jaar. Microsoft's strategie evolueert richting een agent-stack: Copilot (chat/search), Cowork (gedelegeerde taken) en Autopilot (autonoom).

**Google** lanceerde zijn Gemini enterprise coworker-agents globaal op 9 december; gespecialiseerde agents zijn in preview. Ondanks deze uitbreiding neemt het marktaandeel in API-spending af.

**Benelux-context**: KPMG rapporteerde in juni 2026 dat de voornaamste uitdagingen voor Nederlandse middelgrote bedrijven niet langer technologisch zijn, maar liggen in adoptie, vaardigheden en governance. Adoptiecijfers voor Nederland en België (49-52%) liggen boven het Europees gemiddelde van 42%, maar opschaling in productie blijft een knelpunt – vooral in België (6% op schaal vs. 12% in NL).

**Bronnen:** [Futurum – enterprises kiezen AI hub](https://futurumgroup.com/insights/enterprises-are-choosing-an-ai-hub-and-openai-is-losing-ground-to-anthropic/) · [Menlo Ventures – State of Enterprise AI 2026](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/) · [Microsoft/Barclays](https://www.investing.com/news/transcripts/microsoft-at-barclays-tech-conference-ai-push-gains-enterprise-traction-93CH-5077743)

---

## 💡 Ctac-relevantie

**Modelkeuze wordt strategisch**: De combinatie van Opus 5.6's codeersterkte en lagere prijs versus Astra's multimodale capaciteiten maakt dit een keuze die Ctac per use case moet maken – en niet meer als vanzelfsprekend op één leverancier vertrouwen. Voor klantproposities in sectoren als gezondheidszorg (audio/video-analyse) is Astra interessanter; voor software-delivery-toepassingen ligt Opus 5.6 voor de hand.

**MCP-security wordt boardroom-thema**: De combinatie van de mcp-use CVE en de eerste werkelijke autonome AI-aanval op een medisch systeem maakt security van agentic tooling urgent. Als Ctac klanten helpt MCP-based agents te bouwen, is security-by-design nu een expliciete verkoopbelofte en competitieve differentiator.

**EU AI Act compliance-dienstverlening**: De activering van de markerings-verplichting per 2 december 2026 en het komende high-risk regime (december 2027) creëren een concreet compliance-vraagstuk voor klanten in de publieke sector, zorg en finance – sectoren waar Ctac actief is. Er liggen kansen in het aanbieden van een AI-audit of readiness-scan.

**Benelux-opportuniteit**: Het KPMG-inzicht dat de bottleneck is verschoven van technologie naar adoptie en governance past precies in de propositie die Ctac kan versterken: niet alleen bouwen, maar ook begeleiden bij invoering, training en organisatieverandering.

---

## 📚 Bronnen & verder lezen

- [Turingpost – 24 modelreleases december 2026](https://www.turingpost.com/p/models-of-december-2026)
- [DataCamp – Claude Opus 5.6 vs GPT-6.3 Astra](https://www.datacamp.com/blog/claude-opus-5-6-vs-gpt-6-3-astra)
- [Airosetta – Claude 5.6 vs GPT-6.3 Astra](https://www.airosetta.com/en/news/claude-5-6-vs-gpt-6-3-astra)
- [artificialintelligenceact.eu – implementation timeline](https://artificialintelligenceact.eu/implementation-timeline/)
- [Bernitsas Law – EU AI Act 2026 recap](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027/)
- [BrightDefense – EU AI Act enforcement update](https://www.brightdefense.com/news/eu-ai-act-delay-keeps-2026-compliance-pressure/)
- [Holmsecurity – autonome AI-aanvallen december 2026](https://support.holmsecurity.com/knowledge/december-2026-security-update-autonomous-ai-attack-agents-and-third-party-breaches)
- [Check Point – 21 december threat intelligence report](https://research.checkpoint.com/2026/21st-december-threat-intelligence-report/)
- [ExplainX – CVE-vloed december 2026](https://explainx.ai/blog/ai-vulnerability-flood-19081-cves-december-2026-epoch-panic-patching-security-jobs)
- [Futurum – enterprises kiezen AI hub](https://futurumgroup.com/insights/enterprises-are-choosing-an-ai-hub-and-openai-is-losing-ground-to-anthropic/)
- [Menlo Ventures – State of Enterprise AI 2026](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)
- [KPMG – AI bij middelgrote bedrijven NL](https://assets.kpmg.com/content/dam/kpmgsites/nl/pdf/2026/de-huidige-stand-van-ai-bij-middelgrote-bedrijven.pdf.coredownload.inline.pdf)
