---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2027-01-01
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 2027-01-01

## 🔑 Highlights van de dag

- **OpenAI GPT-6.2 Astra & Sol:** OpenAI sloot het jaar af met de introductie van twee nieuwe modellen: Astra (frontier) en Sol (alledaags gebruik, 20% goedkoper dan GPT-6 Astra), beschikbaar voor Plus-, Pro-, Enterprise- en Edu-gebruikers. De sequentie ten opzichte van GPT-5.6 Sol/Terra/Luna is nog onduidelijk.
- **Anthropic verslaat OpenAI in enterprise-adoptie:** Voor het eerst heeft Anthropic een hogere adoptiegraad in zakelijke omgevingen dan OpenAI, al liggen concurrentiedruk van Google en Microsoft op de loer.
- **EU AI Act-klok tikt:** Bestaande GPAI-modellen (op de markt vóór augustus 2025) moeten vóór **2 augustus 2027** compliant zijn. De AI Office handhaaft actief met boetes tot €15 mln of 3% van de wereldwijde omzet.
- **"Instruction rotsquatting":** Nieuwe aanvalsvector waarbij kwaadwillenden namen registreren die door agentic AI-instructiebestanden (AGENTS.md, CLAUDE.md) nog worden gerefereerd — een directe bedreiging voor organisaties die AI-agenten inzetten.
- **Nederland bouwt AI-souvereiniteit:** De AI-supercomputer in Groningen (€200 mln) krijgt in januari 2027 een nieuwe directeur; het kabinet publiceert begin 2027 zijn plan voor nationale AI-infrastructuur.

---

## 🧠 Technologie & Modellen

**OpenAI GPT-6.2 Astra en Sol** zijn beschikbaar gesteld aan Enterprise-, Edu- en Pro-gebruikers. Astra positioneert zich als het frontier-model; Sol is goedkoper en gericht op dagelijks gebruik via ChatGPT Work en Codex. In de API zijn de inputprijzen 20% lager dan bij GPT-6 Astra. ([OpenAI](https://openai.com/index/introducing-gpt-6-2-astra-sol/))

**Google Gemini 3.7 Flash** hanteert per 1 januari 2027 een nieuwe prijsstructuur: $1,50/1M inputtokens en $7,50/1M outputtokens. Dit model positioneert Google als prijscompetitief alternatief voor OpenAI's middensegment. ([Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-3-7-flash/))

**Open-source modellen** blijven terrein winnen. ICLR 2027-papers benchmarken Qwen3.8-27B, Gemma 4 31B, DeepSeek-V4.1-Flash en Mistral Large 3. Op domeinspecifieke taken (chemie, systeemredeneren) blijven proprietary modellen doorgaans beter, maar de kloof wordt kleiner. ([arXiv](https://arxiv.org/pdf/2612.48086), [Hugging Face](https://discuss.huggingface.co/t/inferbench-open-source-llm-inference-benchmarking-and-correctness-aware-evaluation-framework/194348))

**Humanoid robotica:** XPeng start in januari 2027 de massaproductie van zijn IRON humanoid robot. De CEO schat dat robots uiteindelijk winstgevender worden dan auto's. Vroeg, maar het tempo van de robotica-sector is niet te negeren. ([TechCrunch](https://techcrunch.com/2026/12/29/xpeng-ceo-says-humanoid-robots-could-become-more-profitable-than-its-cars/))

---

## 🏛️ Governance & Ethiek

**EU AI Act – GPAI-compliance deadline nadert.** Modellen die vóór 2 augustus 2025 op de markt waren, krijgen een overgangsperiode tot **2 augustus 2027**. Daarna geldt volledig handhaving door de AI Office, inclusief boetes tot €15 mln of 3% van de jaaromzet. De high-risk AI-regels (Annex III) volgen op 2 december 2027. De vrijwillige GPAI Code of Practice biedt vooralsnog beperkte zekerheid voor aanbieders. ([Bright Defense](https://www.brightdefense.com/news/eu-ai-act-delay-keeps-2026-compliance-pressure/), [AI Info](https://ai.info/ethics/eu-ai-act-enforcement-fines-global-regulation-2026))

**Nederland:** Het kabinet presenteert begin 2027 zijn uitwerking voor nationale AI-infrastructuur en rekenkracht. Er loopt ook onderzoek naar een Nederlands AI-veiligheidsinstituut. Per december 2027 geldt de verplichting van menselijk toezicht bij AI-gestuurde besluiten in sollicitaties en leningen. ([Computable](https://www.computable.nl/2026/11/06/kabinet-wil-ai-ontwikkeling-meer-sturen/))

**VS:** New York voert per 1 januari 2027 een registratieplicht in voor frontier AI-aanbieders. Dit duidt op een toenemende regulatoire druk op statelijk niveau in de VS, parallel aan de EU.

---

## 🔐 Security & Risk

**"Instruction rotsquatting"** is de nieuwste agentic-aanvalsvector: aanvallers registreren package- of domeinnamen die verouderde instructiebestanden van AI-agenten (zoals AGENTS.md of CLAUDE.md) nog refereren. Bij elke agentic run laadt het systeem dan kwaadaardige instructies. Organisaties die agents inzetten moeten instructiebestanden actief beheren en auditen.

**HaloPSA-zero-day (CVE-2026-160777, CVSS 9.3):** CISA heeft federale instanties opgedragen dit lek vóór 3 januari te patchen. Geautomatiseerde agentic offensieve frameworks scannen actief het platform. ([The Hacker News](https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html))

**Cisco CVSS 10.0 VPN-lek:** Een actief uitgebuit RCE-lek in ASA- en FTD-firewalls. Patches zijn beschikbaar; workaround bestaat niet. ([The Hacker News](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html))

**Post-quantum cryptografie:** Zowel OpenAI als Anthropic kondigen aan in H1 2027 over te stappen naar post-quantum crypto voor hun systemen. Enterprise-organisaties die AI-APIs gebruiken, moeten hier rekening mee houden in hun eigen infrastructuurplanning. ([Schneier on Security](https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html))

**CVE-volume explosiever:** Het NVD publiceerde in 2026 (jan–nov) meer dan 107.000 softwarefouten — meer dan het dubbele van heel 2025. AI-tools versnellen zowel het ontdekken als het misbruiken van kwetsbaarheden. ([TechCrunch](https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/))

---

## 📈 Markt & Adoptie

**Microsoft** rapporteerde 19% omzetgroei in Q1 2027, hoofdzakelijk gedreven door Azure AI-vraag. Analisten twijfelen nog of dit brede enterprise-adoptie weerspiegelt of concentratie bij een klein aantal grote klanten. De Copilot-productlijn groeit, maar winstgevendheid op schaal is nog niet aangetoond. ([CIO Dive](https://www.ciodive.com/news/Microsoft-Google-booming-AI/873258/))

**Anthropic verslaat OpenAI in business-adoptie** – voor het eerst. Bedreigingen blijven: Google en Microsoft intensiveren hun aanbod en kunnen Anthropic's voorsprong snel wegdrukken. AWS lanceerde bovendien *Claude Platform on AWS*, wat Anthropic een grotere enterprise-distributie geeft maar ook afhankelijkheden creëert. ([VentureBeat](https://venturebeat.com/technology/anthropic-finally-beat-openai-in-business-ai-adoption-but-3-big-threats-could-erase-its-lead))

**Microsoft + IBM** werken samen aan een AI-agentplatform. **Perplexity** lanceert zijn "Computer"-agent voor enterprise, gericht op taken die nu Microsoft 365 Copilot en Salesforce Einstein doen. Dit duidt op toenemende concurrentie in de agentic middleware-laag. ([CIO Dive](https://www.ciodive.com/news/microsoft-ibm-team-up-ai-agent-platform/874152/), [VentureBeat](https://venturebeat.com/technology/perplexity-takes-its-computer-ai-agent-into-the-enterprise-taking-aim-at))

**Agentic AI:** IDC-onderzoek in opdracht van AWS: 65% van enterprise-organisaties verwacht volledige agentic AI-implementatie in 2027. Gartner raamt de wereldwijde AI-uitgaven op $2,7 biljoen in 2026. ([AWS](https://aws.amazon.com/isv/resources/agentic-ai-idc-study/))

---

## 💡 Ctac-relevantie

**EU AI Act – actie vereist in H1 2027.** De deadline van 2 augustus 2027 voor bestaande GPAI-modellen is nu acht maanden weg. Ctac-klanten die AI-modellen van OpenAI, Google of Anthropic inzetten in bedrijfskritische processen, moeten hun risicoklassificaties afronden en documentatie op orde brengen. Dit is een concrete advies- en implementatie-opportunity voor de AI-unit: help klanten hun compliance-readiness meten.

**Agentic AI is de volgende competentiefront.** De combinatie van IDC-cijfers (65% volledige implementatie in 2027), de Perplexity- en Microsoft/IBM-bewegingen, en de opkomst van instruction rotsquatting als aanvalsvector laat zien dat agentic AI niet meer experimenteel is. Ctac zou moeten nadenken over een agentic security-checklist als onderdeel van haar AI-propositie.

**Post-quantum en AI-security voor enterprise-klanten.** De stap van Anthropic en OpenAI naar post-quantum cryptografie, gecombineerd met het explosief groeiende CVE-volume, maakt een AI-gerichte security-scan tot een relevant aanbod in 2027. Zeker voor klanten in finance en overheid, die eerder geraakt worden door compliance-eisen.

**Nederland als kans:** De Groningse AI-fabriek en het aankomende kabinetsplan voor nationale AI-infrastructuur openen deuren voor Ctac in de publieke sector. Volg wie de aanbestedingen gaat begeleiden.

---

## 📚 Bronnen & verder lezen

- [OpenAI – Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/)
- [Google – Gemini 3.7 Flash](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-3-7-flash/)
- [TechCrunch – XPeng humanoid robots](https://techcrunch.com/2026/12/29/xpeng-ceo-says-humanoid-robots-could-become-more-profitable-than-its-cars/)
- [Bright Defense – EU AI Act enforcement deadlines](https://www.brightdefense.com/news/eu-ai-act-delay-keeps-2026-compliance-pressure/)
- [AI.info – EU AI Act enforcement & fines](https://ai.info/ethics/eu-ai-act-enforcement-fines-global-regulation-2026)
- [Computable – Kabinet wil AI-ontwikkeling sturen](https://www.computable.nl/2026/11/06/kabinet-wil-ai-ontwikkeling-meer-sturen/)
- [NOS – Groningse AI-supercomputer](https://nos.nl/artikel/2631965-groningse-ai-supercomputer-moet-nederland-minder-afhankelijk-maken-van-buitenland)
- [The Hacker News – CISA HaloPSA patch order](https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html)
- [The Hacker News – Cybersecurity predictions 2027](https://thehackernews.com/2026/12/when-attackers-move-at-machine-speed-7.html)
- [TechCrunch – AI security holes 2027](https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/)
- [The Hacker News – Cisco CVSS 10.0 VPN flaw](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html)
- [Schneier on Security – AI cryptography crisis](https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html)
- [CIO Dive – Microsoft & Google AI revenue](https://www.ciodive.com/news/Microsoft-Google-booming-AI/873258/)
- [VentureBeat – Anthropic beats OpenAI in business adoption](https://venturebeat.com/technology/anthropic-finally-beat-openai-in-business-ai-adoption-but-3-big-threats-could-erase-its-lead)
- [CIO Dive – Microsoft + IBM AI agent platform](https://www.ciodive.com/news/microsoft-ibm-team-up-ai-agent-platform/874152/)
- [VentureBeat – Perplexity Computer agent enterprise](https://venturebeat.com/technology/perplexity-takes-its-computer-ai-agent-into-the-enterprise-taking-aim-at)
- [AWS – Agentic AI IDC study](https://aws.amazon.com/isv/resources/agentic-ai-idc-study/)
- [arXiv – OrganicBench LLM chemical reasoning](https://arxiv.org/pdf/2612.48086)
