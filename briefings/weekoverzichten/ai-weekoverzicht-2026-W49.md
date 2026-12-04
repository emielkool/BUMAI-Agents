---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Week: 2026-W49
Datum: 2026-12-05
Status: Afgerond
tags:
  - weekoverzicht
---

# AI Weekoverzicht – Week 49, 2026

> Synthese van de AI-ontwikkelingen van 30 november t/m 4 december 2026. Deze week waren er geen afzonderlijke dagbriefings beschikbaar; de syntheseblokken zijn gevuld op basis van directe webbronnen.

---

### Maandag 30 november

*(geen briefing beschikbaar voor deze dag)*

---

### Dinsdag 1 december

*(geen briefing beschikbaar voor deze dag)*

---

### Woensdag 2 december

*(geen briefing beschikbaar voor deze dag)*

---

### Donderdag 3 december

*(geen briefing beschikbaar voor deze dag)*

---

### Vrijdag 4 december

*(geen briefing beschikbaar voor deze dag)*

---

## 🏆 Weekhighlights

**1. Amazon betreedt de open-weight arena met Ergo**
Amazon lanceerde op 1 december zijn eerste open-weight model: Ergo, een model met 1,1 biljoen parameters, specifiek ontworpen voor long-horizon taken en AI-agentworkflows. Het is direct beschikbaar (via AWS) en positioneert Amazon als serieuze concurrent van Meta's Llama-reeks. De benchmark-claims zijn echter gebonden aan eigen chips die nog niet breed beschikbaar zijn – voorzichtigheid geboden bij directe vergelijking.

**2. NSA slaat alarm over AI en encryptie – aanvalstempo exploits verdrievoudigd**
De NSA waarschuwde publiekelijk dat AI een "significant threat to cryptographic systems" vormt en riep operators van nationale veiligheidssystemen op de overstap naar post-quantum cryptografie te versnellen. Tegelijkertijd toonde AWS-honeypotdata dat de mediane tijd voor een AI-gedreven exploit te bereiken van 19,5 uur (2024) naar 107 minuten (2026) is gedaald. Een demonstratie op een nep-MCP-server liet zien hoe een AI-agent 94 acties voltooide in 12,7 minuten. Dit is geen hype meer.

**3. DeepSeek introduceert veiligheidspoort voor open-weight releases**
DeepSeek publiceerde op 3 december zijn AI Systemic Risk Management Policy: de meest capabele modellen krijgen een tiered review-systeem waarbij de AI Technology Ethics Committee moet goedkeuren vóór open-weight release. Dit is een fundamentele koerswijziging voor een bedrijf dat zijn reputatie bouwde op radicale openheid. Bloomberg kopte dat DeepSeek mogelijk niet meer alle modellen open source uitbrengt – een signaal dat ook Chinese labs de veiligheidsdruk voelen.

**4. EU AI Act: twee nieuwe verboden actief per 2 december**
Vanaf woensdag 2 december zijn twee nieuwe EU AI Act-verboden van kracht: AI-systemen die non-consensuele intieme beelden genereren en kindermisbruikmateriaal. Ook de deadline voor machine-readable marking van synthetische content (voor generatieve systemen vóór 2 augustus 2026 op de markt) verstreek. De high-risk verplichtingen (Annex III) zijn echter uitgesteld tot december 2027 – de tijdsdruk voor enterprise-implementaties is daarmee verminderd.

**5. Google MedGemma 2 transformeert medische AI van Q&A naar agents**
Google lanceerde MedGemma 2 (3-4 december), gebouwd op Gemma 4, die patiëntdossiers kan raadplegen, klinische berekeningen uitvoert en richtlijnen citeert. De overstap van vraagbeantwoording naar agentic AI in het medische domein is structureel relevant: zorgorganisaties krijgen een open (zij het gated) basis voor eigen productontwikkeling.

---

## 🔍 Domeinpatronen

### 🧠 Technologie & Modellen

De rode draad deze week: open-weight modellen als strategisch wapen én risicofactor tegelijk. Amazon en Google voegen serieuze gewichten toe aan het open-source ecosysteem (Ergo voor agents, MedGemma 2 voor zorg), terwijl DeepSeek als eerste grote speler zijn open-weight beleid afknelt op veiligheidsgronden. Dit markeert een volwassenwording van de sector: open is niet meer vanzelfsprekend neutraal. Verder: Cursor werd omgedoopt tot Grok Build, Salesforce bracht een open voice-agent model uit op Gemma. Anthropic vertraagde zijn volgende training run om veiligheidsredenen – en deed cryptografisch onderzoek. De frontrunners bewegen langzamer, de challengers bewegen slimmer.

### 🏛️ Governance & Beleid

December 2 was een harde compliance-datum onder de EU AI Act – twee verboden actief, synthetic content marking verplicht. High-risk verplichtingen zijn uitgesteld tot 2027. In de VS stelde het White House AI Task Force zijn eerste concrete veiligheidsdeadlines voor frontier AI-ontwikkelaars. Chip-export bleef in het nieuws: Jensen Huang bevestigde in een hoorzitting dat AI-chips zijn gesmokkeld naar China; Chinese bedrijven verschuiven infrastructuurinvesteringen naar binnenlandse leveranciers. DeepSeek's safety-policy is in dit geopolitieke klimaat te lezen als strategische dekking.

### 🔐 Security & Risk

Dit was de security-week van het jaar. Drie parallelle lijnen: (1) de AI-als-aanvalstool-curve versnelt dramatisch (107 minuten mediaan voor exploits), (2) de NSA trekt de post-quantum kaart voor nationale systemen, en (3) AI-tools worden actief misbruikt in commerciële breaches (DoorDash). Het Congressional House-hearing op 10 december over resilience en AI-dreigingen komt op precies het juiste moment. Voor organisaties die MCP-servers inzetten of AI-agents publiek blootstellen: de honeypot-data van Amazon is een directe wake-up call. Hype-check: het meningsverschil tussen de NSA en CISA over de urgentie van de encryptiedreiging wijst erop dat de echte impact nog niet kwantificeerbaar is.

### 📈 Markt & Adoptie

88% van de organisaties gebruikt AI in minstens één functie, maar slechts 44% schaalt enterprise-breed. De aankoop van AI-oplossingen verslaat bouwen: 76% van enterprise use cases is nu ingekocht (vs. 53% in 2024). Enterprise AI deployment spend bereikte ~$177 miljard in september 2026. Anthropic staat naar verwachting in de Nasdaq 100-reconstitutie van december. De marktdynamiek verschuift naar consolidatie bij grote spelers terwijl enterprise-adoptiekloven groeien tussen frontrunners en achterblijvers – ook binnen sectoren als consultancy en IT-dienstverlening.

---

## 💼 Ctac-weekperspectief

- **MCP-security direct aanpakken:** De AWS-demonstratie dat een AI-agent via een MCP-server 94 aanvalsstappen uitvoert in 12 minuten maakt MCP-beveiliging niet optioneel. Als Ctac MCP in klantimplementaties of eigen tooling inzet, is een security-review nu urgent – dit moet op de agenda van het AI-architectuuroverleg volgende week.

- **EU AI Act compliance check voor generatieve klantoplossingen:** De 2 december-deadline is verstreken. Klanten die generatieve systemen vóór augustus 2026 hebben uitgerold, hadden machine-readable content marking klaar moeten hebben. Praktische stap: controleer actieve klantprojecten op compliance-status en communiceer proactief over de tijdlijn naar de 2027 high-risk verplichtingen.

- **Amazon Ergo als alternatief voor enterprise-agentworkflows evalueren:** Ergo is specifiek ontworpen voor long-horizon agent-taken. Voor Ctac-klanten met data-soevereiniteitswensen (geen cloud-only) biedt een open-weight model nieuwe opties. Plan een technische evaluatie naast Llama en Mistral.

- **Gesprekspunt met klanten in de zorg: MedGemma 2:** Google's open (gated) medisch model verlaagt de instapdrempel voor zorgklanten die willen experimenteren met klinische AI-agents. Ctac's healthcare-proposities kunnen hier concreet op inspelen – identificeer welke klanten baat hebben bij een proof-of-concept.

---

## 📚 Bronnenlijst

- [The Neuron – AI Today December 4, 2026](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-4-2026/)
- [AI News – December 4, 2026 (aienews.org)](https://aienews.org/digest/2026-12-04/)
- [Amazon releases open-weight Ergo model – CNBC](https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html)
- [Amazon Ergo: first open-weight model – TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
- [Google releases MedGemma 2 – Gate.com](https://www.gate.com/news/detail/google-releases-medgemma-2-open-source-medical-ai-agent-26053493)
- [Google MedGemma 2 als AI Agent – H2S Media](https://www.how2shout.com/news/medgemma-2-google-open-medical-ai-agent.html)
- [DeepSeek may halt open-weight release – Bloomberg](https://www.bloomberg.com/news/articles/2026-12-03/deepseek-may-limit-open-source-releases-citing-safety-issues)
- [DeepSeek Systemic Risk Policy – CASRAI](https://casrai.org/news/deepseek-systemic-risk-policy-open-weight-release-limits-2026)
- [DeepSeek safety conditions open-weight – RuntimeWire](https://runtimewire.com/article/deepseek-puts-a-safety-gate-in-front-of-its-next-open-weight-release)
- [NSA en AI: dreiging voor encryptie – Insurance Journal](https://www.insurancejournal.com/news/national/2026/12/04/894569.htm)
- [NSA en AI encryption risk – NPR](https://www.npr.org/2026/12/03/nx-s1-6063516/nsa-and-ai-companies-say-data-encryption-is-at-risk-heres-what-that-means)
- [AI agent 94-step intrusion – The Register](https://www.theregister.com/security/2026/12/03/amazon-watched-ai-agent-complete-a-94-action-intrusion-attempt-in-127-minutes/5314115)
- [ZeroHour Daily Brief 2026-12-04](https://zerohour.day/brief/2026-12-04)
- [EU AI Act December 2026 bans – Pavitra MS](https://pavitrams.com/ai-agents/eu-ai-act-december-2026-bans-and-marking-rules/)
- [AI Governance Regulations 2026 – DeepInspect](https://www.deepinspect.ai/blog/ai-governance-regulations)
- [Enterprise AI Adoption 2026 – Azumo](https://azumo.com/artificial-intelligence/ai-insights/enterprise-ai-adoption-statistics)
- [Enterprise AI Adoption Statistics – Ryzlabs](https://www.ryzlabs.com/guides/enterprise-ai-adoption-statistics)
- [Hello Growth – AI news December 2026](https://hellogrowth.ai/en/blog/ai-news-december-2026)
