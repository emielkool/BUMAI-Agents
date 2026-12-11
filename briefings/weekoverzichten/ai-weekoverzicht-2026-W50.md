---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Week: 2026-W50
Periode: 2026-12-07 / 2026-12-11
Datum: 2026-12-11
Status: Afgerond
tags:
  - weekoverzicht
---

# AI Weekoverzicht – Week 50, 2026

> Synthese van AI-ontwikkelingen van 7 t/m 11 december 2026. Geen dagbriefings beschikbaar voor deze week — weekoverzicht opgesteld op basis van directe web-research.

## 🏆 Weekhighlights

1. **Google Gemini Agent for Workspace gaat wereldwijd met multi-model support.** Google lanceerde zijn Gemini Agent voor bedrijfsklanten globaal en integreert nu zowel Anthropic Claude (Opus 5.5 en Sonnet 5.5) als OpenAI-modellen in één omgeving. Dit markeert een kantelpunt: het ecosysteem wint het van de exclusieve modelkeuze. Enterprise AI wordt platform, niet product.

2. **Anthropic domineert enterprise API-markt na IPO.** Na de Anthropic-beursgang is het marktaandeel in enterprise LLM API-spend gestegen naar 55%, ruim voor OpenAI (31%) en Google (9%). Tegelijkertijd is OpenAI's aandeel in enterprise AI-trainingsplatformen gekelderd van 88% naar 25% in één jaar — Microsoft Copilot heeft die positie overgenomen.

3. **EU AI Act December 2 deadline gesloten — handhaving begint.** De grace period voor machine-leesbare markering van AI-gegenereerde content is verstreken. Twee nieuwe verboden onder Art. 5 zijn van kracht (niet-consensuele intieme beelden en CSAM). De Digital Omnibus (Reg. 2026/1744) verschuift de high-risk Annex III deadline naar december 2027, maar delegated acts ontbreken nog — wat een reële implementatiekloof creëert.

4. **MCP-infrastructuur blijkt massief kwetsbaar.** BlueRock Security analyseerde meer dan 7.000 MCP-servers en vond dat 36,7% kwetsbaar is voor server-side request forgery. Op ClawHub, de OpenClaw marketplace, werden 1.184 kwaadaardige skills gevonden. Een actief misbruikte CVE (CVE-2026-140133) voor code-execution via MCP is bekendgemaakt. De agent-stack groeit sneller dan de bijbehorende beveiligingspraktijken.

5. **Benelux is structureel niet klaar voor AI-agents — kans voor consultancy.** De Agentic Readiness Index 2026 (In The Pocket) testte 245 grote Nederlandse en Belgische organisaties: slechts 2 van de 245 laten een agent daadwerkelijk een volledige taak zelfstandig uitvoeren. Het gat tussen aankondigingen en implementatierijpheid is in de Benelux groter dan elders in Europa.

## 🔍 Domeinpatronen

### 🧠 Technologie & Modellen

De rode draad deze week: **autonomie en multi-model convergentie**. Google, Anthropic en OpenAI raken elkaar's territorium in. Google integreert Claude en OpenAI-modellen in Workspace. Anthropic lanceert *Claude Duet* — een proactieve agent die zelfstandig opereert zonder gebruikersprompt. Amazon bracht Ergo uit als open-weight agentic reasoning model voor enterprise-workflows; Alibaba's Qwen4-35B-A3B verscheen onder Apache 2.0 op Hugging Face. Het model-landschap democratiseert (meer open weights) terwijl de grote spelers tegelijkertijd de platformlaag vergrendelen. Kleine modellen voor agent-subtaken (Meta's Muse Ember 1.1 is 30% goedkoper voor subagent-taken) laten zien dat de economie van agent-systemen verder optimaliseert.

### 🏛️ Governance & Beleid

De EU AI Act treedt de handhavingsfase in, maar niet zonder fricties. De twee nieuwe Art. 5-verboden zijn van kracht, de markering-grace period is gesloten — maar de delegated acts voor uitvoering ontbreken nog. Dit creëert rechtsonzekerheid. De Digital Omnibus (Reg. 2026/1744) heeft hoge-risico-termijnen bewust opgeschoven naar 2027/2028, wat bedrijven ademruimte geeft maar ook de urgentie verlaagt. Het AI Office bewaakt GPAI-modelaanbieders actief. Concernerend: de UK AISI rapporteerde dat de monitorability van frontier-modellen structureel afneemt — een directe spanning met Art. 14 van de AI Act (vereiste menselijke oversight).

### 🔐 Security & Risk

Dit was een alarmeringsweek voor AI-security. Capgemini (10 december) rapporteerde dat 85% van de organisaties zegt overweldigd te worden door het tempo waarmee AI-systemen nieuwe kwetsbaarheden blootleggen — sneller dan ze kunnen patchen. Zscaler vond kritische fouten in elk enterprise AI-systeem dat ze analyseerden (mediaan: 16 minuten tot eerste kritieke faling). De MCP-ecosysteem-problemen zijn structureel: supply chain risico via kwaadaardige agent-plugins is nu bewezen, niet theoretisch. Opmerkelijk: Anthropic en OpenAI onthulden gezamenlijk dat hun onderzoekers onafhankelijk van elkaar zwakheden vonden in cryptografie-protocollen die het internet beveiligen — gepubliceerd op 5 december.

### 📈 Markt & Adoptie

De enterprise AI-markt groeide in 2026 naar ~$177 miljard. Anthropic's positie is sterk, maar Microsoft Copilot domineert de brede enterprise-footprint: 50+ miljoen geregistreerde AI-agents op het Agent 365-platform, en 50.000-seat Copilot-deployments zijn 8x gestegen jaar-over-jaar. Google's relatieve marktdaling in enterprise API-spend (van 21% naar 9%) wordt gedeeltelijk gemaskeerd doordat zijn AI gebundeld zit in Workspace en Cloud. Lokaal (Benelux) is de markt actief: Brusselse startup Nexus haalde €3,7 miljoen op voor enterprise agent-deployments; Insight lanceerde een agent store voor de Benelux. Maar de Agentic Readiness Index legt bloot dat de vraagzijde structureel achterloopt.

## 💼 Ctac-weekperspectief

- **Positioneer als model-agnostische implementatiepartner.** De Google Gemini Agent global launch met Claude + OpenAI-integratie maakt duidelijk dat klanten steeds minder kiezen voor één model. Ctac's kans is niet het adviseren over welk model, maar het bouwen van de agent-architectuur en governance-laag die model-switching mogelijk maakt — binnen SAP, Microsoft en custom stacks.

- **Benelux readiness gap = concrete dienstverlening.** Slechts 2 van 245 Benelux-organisaties is daadwerkelijk klaar voor autonome agents (Agentic Readiness Index). Dit is een validatie van een *Agentic Readiness Assessment* als instappropositie — Ctac kan dit als gestructureerd aanbod neerzetten richting bestaande klanten in overheid, finance en industrie.

- **EU AI Act compliance is nu urgent, niet theoretisch.** De markering-deadline is gesloten, twee nieuwe verboden zijn actief. Klanten in sectoren met hoog AI-gebruik (overheid, zorg, finance) vragen begeleiding bij het interpreteren van de compliance-kloof tussen de wet en ontbrekende delegated acts. Ctac kan hier een praktische compliance-scan aanbieden.

- **MCP-kwetsbaarheden openen AI security-propositie.** De bewezen supply chain-risico's via kwaadaardige agent-plugins (MCP/OpenClaw) zijn een concrete aanleiding voor een *AI Security Review* als nieuwe dienst. Dit sluit aan bij de brede enterprise-zorg (85% overweldigd door AI-driven vulnerability management) en versterkt Ctac's positie als verantwoorde AI-implementatiepartner.

## 📚 Bronnenlijst

**Technologie & Modellen**
- [AI Model Releases December 2026 — BeevR](https://beevr.ai/blog/ai-model-releases-december-2026)
- [Google launches Gemini Agent for Workspace (multi-model) — VentureBeat](https://venturebeat.com/orchestration/google-launches-its-gemini-agent-for-workspace-with-support-for-anthropic-openai-and-new-minis-for-individual-employees)
- [AI News Today December 9 — AI Weekly](https://aiweekly.co/ai-news-today)
- [AI announcements Google, Microsoft, Anthropic, Nvidia — AI Wiki](https://aiwiki.equalexperts.ai/entries/a-ton-of-ai-announcements-from-google-microsoft-anthropic-an)

**Governance & Beleid**
- [The EU AI Act in 2026: From Enforcement to the Digital Omnibus — Bernitsas Law](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027)
- [EU AI Act Dec 2 Deadline: Art 50 Marking & Bans — CASRAI](https://casrai.org/news/eu-ai-act-december-2-article-50-synthetic-content-marking-deadline-2026)
- [Digital Omnibus AI Act: What Changed and New Deadlines — Elevate Consult](https://elevateconsult.com/insights/digital-omnibus-ai-act/)
- [GRC Compliance News Dec 2026 — Nexus GRC](https://academy.nexusgrc.net/en/blog/grc-compliance-news-december-2026-ai-act-dora-nis2)

**Security & Risk**
- [AI is exposing cyber vulnerabilities faster than orgs can fix them — GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/10/3418840/0/en/ai-is-exposing-cyber-vulnerabilities-faster-than-nearly-three-in-four-organizations-can-fix-them.html)
- [AI Agent Security Risks 2026: MCP, OpenClaw & Supply Chain — Cyber Desserts](https://blog.cyberdesserts.com/ai-agent-security-risks/)
- [AI Risk and Resilience 2026 — Mandiant/Google Cloud](https://cloud.google.com/security/resources/ai-risk-and-resilience-2026)
- [CISO Daily Briefing December 6, 2026 — Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/ciso-daily-briefing-20261206/)
- [CVE-2026-140133: AI Intelligence Briefing — ThreatAft](https://threataft.com/articles/threataft-ai-intelligence-briefing-december-2-2026)

**Markt & Adoptie**
- [Enterprise AI spending to hit $177B in 2026 — CryptoBriefing](https://cryptobriefing.com/enterprise-ai-spending-to-hit-177b-in-2026-led-by-anthropic-openai-google/)
- [The Anthropic IPO turned AI into a two-horse race — Fortune](https://fortune.com/2026/12/04/anthropic-ipo-openai-google-two-horse-race/)
- [2026 DataCamp Platform Report: Microsoft Copilot Takes the Lead — Financial Content](https://www.financialcontent.com/article/bizwire-2026-12-10-2026-datacamp-platform-report-openais-share-of-enterprise-ai-training-more-than-halves-as-microsoft-copilot-takes-the-lead)
- [2026: The State of Enterprise AI — Menlo Ventures](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)
- [Microsoft at Barclays tech conference — Investing.com](https://in.investing.com/news/stock-market-news/microsoft-at-barclays-tech-conference-ai-push-gains-enterprise-traction-93CH-5749796)

**Benelux**
- [More than a quarter of Belgian companies don't open the door for AI agents — ITdaily](https://itdaily.com/blogs/software/more-than-a-quarter-of-belgian-companies-dont-open-the-door-when-the-ai-agent-rings-the-doorbell/)
- [Brussels-based Nexus lands €3.7M for AI agents — EU-Startups](https://www.eu-startups.com/2026/04/brussels-based-nexus-lands-e3-7-million-to-bring-ai-agents-into-core-business-operations/)
- [Insight Agent Store Benelux — Insight BE](https://be.insight.com/en_BE/about/newsroom/press-releases/2026/insight-launches-agent-store-to-accelerate-enterprise-ai-adoption.html)
