---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-15
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 15 december 2026

## 🔑 Highlights van de dag

- **DeepSeek V4.1 Flash 1214** uitgebracht op 14 december, en DeepSeek onthult ook werk aan zelf-verbeterende AI – het Chinese lab blijft indrukwekkende technische voortgang boeken op eigen chips (Huawei + Nvidia).
- **OpenAI verliest enterprise-momentum**: aandeel in AI-trainingsmarkt kelderde van 88% (2025) naar 36% (2026), terwijl Microsoft Copilot en Claude marktaandeel winnen (DataCamp, december 2026).
- **EU AI Act mijlpaal verstreken**: de deadline voor markering van AI-gegenereerde content (pre-augustus 2026 systemen) is op 2 december gepasseerd – handhaving loopt nu.
- **MCP supply chain aanval**: zotero-mcp-server 0.18.1 gecompromitteerd via gestolen maintainer credentials (10 december) – een alarmsignaal voor iedereen die AI-agenten met MCP-tooling bouwt.
- **Google Gemini herontworpen** als actieve consumer-agent (winkelen, bellen), waarna Meta-koers 4% daalde – de strijd om de AI-assistent-laag verscherpt zich.

## 🧠 Technologie & Modellen

December 2026 is een drukke releasemaand: meer dan 33 bevestigde modelreleases van 23 providers in dertig dagen ([BenchLM](https://benchlm.ai/model-updates/releases/december-2026)). De opvallendste ontwikkelingen:

- **DeepSeek V4.1 Flash 1214** (14 dec) – snelste release van DeepSeek tot nu toe; het lab bevestigt tevens dat zijn nieuwste modellen getraind zijn op zowel Huawei- als Nvidia-hardware, en publiceert onderzoek naar self-improvement via RL ([LLM Gateway](https://llmgateway.io/timeline)).
- **GPT-6.3 Astra** (OpenAI, 11 dec) – opvolger van GPT-6.2, maar eerste benchmarkresultaten suggereren dat jailbreak-weerstand ten opzichte van GPT-6 Astra iets terugloopt ([Adversa AI](https://adversa.ai/blog/top-genai-security-resources-december-2026/)).
- **Claude Fable 5.2** scoort het hoogst op de BenchLeader Index (83,8 punten) voor modellen uitgebracht in de afgelopen 30 dagen ([BenchLeader](https://www.benchleader.com/releases)).
- **Molmo 3** (Ai2) – open vision-language-modelfamilie (4B/8B) met vrijgegeven gewichten, trainingsdata en code – een solide keuze voor multimodale open-source toepassingen ([Nocode.mba](https://www.nocode.mba/ai-release-tracker/2026/12)).
- **Google Gemini** herontworpen als actieve agent die zelfstandig kan winkelen en bellen, wat direct druk zet op Apple en Meta ([Fox News](https://foxnews.com/live-news/ai-news-models-safety-anthropic-12-14-26)).

## 🏛️ Governance & Ethiek

- **EU AI Act – deadline 2 december verstreken**: generatieve AI-systemen die vóór 2 augustus 2026 op de markt waren, moesten hun output markeren (art. 50). Systemen die dit nog niet deden, staan nu bloot aan handhaving door het AI Office en nationale autoriteiten ([artificialintelligenceact.eu](https://artificialintelligenceact.eu/implementation-timeline/)).
- **Nieuwe verboden actief**: vanaf 2 december zijn ook de verboden op niet-consensuele seksueel expliciete AI-beelden en CSAM van kracht ([FPF](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus/)).
- **High-risk deadlines uitgesteld**: via de AI Omnibus (Regulation EU 2026/1744) zijn de Annex III-verplichtingen verschoven naar december 2027, Annex I naar augustus 2028 – bedrijven krijgen meer tijd, maar kunnen dit niet gebruiken als argument om nu stil te staan ([BernitSas Law](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027)).
- **Dario Amodei op 60 Minutes**: Anthropic-CEO stelt dat geen enkel Anthropic-model te gevaarlijk is om te releasen, terwijl hij tegelijk erkent dat we de binnenkant van deze systemen onvolledig begrijpen. Het risico van menselijk uitsterven schat hij op "veel lager dan 10%" – een uitspraak die de nuance van het veiligheidsdebat illustreert ([Fox News](https://foxnews.com/live-news/ai-news-models-safety-anthropic-12-14-26)).
- **VS vs. China**: een wetsvoorstel (Hawley) zou alle Amerikaanse AI-chip- en onderzoeksexport naar China verbieden, wat de geopolitieke AI-spanning verder verhoogt.

## 🔐 Security & Risk

December kent een opmerkelijke clustering van AI-gerelateerde kwetsbaarheden:

- **CVE-2026-144435** (F5 AI Guardrails/AI Red Team): SSRF-lek, vanaf 9 december actief geëxploiteerd, diezelfde dag aan CISA KEV toegevoegd – een kritieke waarschuwing voor teams die F5's AI-veiligheidsproducten inzetten ([CSA](https://labs.cloudsecurityalliance.org/research/ciso-daily-briefing-20261211/)).
- **CVE-2026-140097** (Vite dev server): unauthenticated RCE/bestandslezing op exposed Vite-servers; de eerste payloads zochten specifiek naar AI-provider API-sleutels ([CSA Frontier Ready](https://labs.cloudsecurityalliance.org/research/frontier-ready-digest-20261214/)).
- **MCP supply chain aanval**: het zotero-mcp-server package (v0.18.1) is op 10 december gecompromitteerd via gestolen maintainer-credentials. Dit is het meest concrete voorbeeld tot nu toe van supply chain risico in het MCP-ecosysteem ([Adversa AI](https://adversa.ai/blog/top-genai-security-resources-december-2026/)).
- **Mops Stealer**: een nieuwe infostealer richt zich specifiek op AI coding agent-mappen; besmette ontwikkelaarscomputers vereisen onmiddellijke revocatie van AI provider en MCP OAuth-tokens.
- **AI-code kwaliteit**: 5,9% van benchmark-geslaagde AI-geschreven CUDA-kernels bevat memory-unsafety – een reminder dat AI-gegenereerde code nog altijd grondige review vereist.
- **Exploitatietempo**: de mediane tijd van CVE-publicatie tot actief misbruik daalde van 127 naar 56 dagen ([IRU Threat Report](https://www.iru.com/blog/quarterly-threat-report-december-2026)).

## 📈 Markt & Adoptie

- **Microsoft Copilot wint de enterprise-trainingsmarkt**: OpenAI's aandeel in bedrijfstraining halveerde (88% → 36%), terwijl Copilot koploper wordt – deels door Claude's opmars en Copilot's brede bundeling ([DataCamp / Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/2026-datacamp-platform-report-openai-140000631.html)).
- **Microsoft 365 Copilot**: 50.000+-seat deployments groeiden 8× YoY; betaalde seats zijn echter slechts ~6% van het totale Office 365-bestand – conversieratio blijft punt van discussie ([Investing.com](https://ng.investing.com/news/stock-market-news/microsoft-at-ubs-global-technology-and-ai-conference-ai-platform-push-93CH-2836671)).
- **Google Cloud als multi-model platform**: nu eerste hyperscaler met Gemini, Claude én OpenAI op één enterprise-platform; Google Cloud–Salesforce Gemini partnership gelanceerd 9 december ([BigGo Finance](https://finance.biggo.com/news/9f56c112-601d-470d-9f4c-88c78be8c691)).
- **Amazon–OpenAI samenwerking** (1 december): bedrijven kunnen generatieve AI-toepassingen bouwen en schalen via AWS – een strategische beweging die AWS's AI-portfoilio versterkt na een moeizaam 2026 ([Forbes](https://www.forbes.com/sites/janakirammsv/2026/12/14/aws-ends-2026-with-a-comeback-and-enters-2027-with-a-clean-ai-strategy/)).
- **Generatieve AI-markt**: groeiprognose naar $3,28 biljoen in 2035, terwijl Microsoft 50 miljoen AI-agenten overschreed ([OpenPR](https://www.openpr.com/news/4713589/generative-ai-market-to-reach-us-3-28-trillion-by-2035-as)).

## 💡 Ctac-relevantie

**Drie directe aandachtspunten voor deze week:**

1. **MCP supply chain risico**: de zotero-mcp-server aanval is een concrete wake-up call. Als Ctac MCP-gebaseerde agent-frameworks bouwt of adviseert, is nu het moment om een checklist op te stellen voor package-verificatie, pinning van versies en token-revocatieprocessen. Dit is iets wat de AI-unit proactief richting klanten kan uitdragen als security due diligence.

2. **EU AI Act compliance – klantgesprek**: de markerings-deadline van 2 december is verstreken. Klanten die generatieve AI-output publiceren zonder markering lopen nu handhavingsrisico. Dit opent een concrete adviesbehoef voor Ctac: AI-audit en compliance-scans als dienst, zeker bij overheids- en financiële klanten.

3. **OpenAI vs. Copilot**: het scherpe verlies van OpenAI's trainings-marktaandeel bevestigt dat de enterprise-markt convergeert richting Copilot en geïntegreerde platforms. Ctac's Microsoft-partnerschap is daarmee strategisch goed gepositioneerd – de vraag is hoe Ctac zich differentieert boven de standaard Copilot-licentieverkoop.

## 📚 Bronnen & verder lezen

- [LLM Gateway – December 2026 model timeline](https://llmgateway.io/timeline)
- [BenchLM – AI Model Releases December 2026](https://benchlm.ai/model-updates/releases/december-2026)
- [BenchLeader – Latest AI model releases](https://www.benchleader.com/releases)
- [Nocode.mba – AI Release Tracker December 2026](https://www.nocode.mba/ai-release-tracker/2026/12)
- [FPF – AI Act implementation timeline (Omnibus)](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus/)
- [BernitSas Law – EU AI Act in 2026: Outlook for 2027](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027)
- [artificialintelligenceact.eu – Implementation Timeline](https://artificialintelligenceact.eu/implementation-timeline/)
- [Adversa AI – GenAI Security December 2026](https://adversa.ai/blog/top-genai-security-resources-december-2026/)
- [CSA – CISO Daily Briefing 11 december](https://labs.cloudsecurityalliance.org/research/ciso-daily-briefing-20261211/)
- [CSA – Frontier Ready Digest 14 december](https://labs.cloudsecurityalliance.org/research/frontier-ready-digest-20261214/)
- [IRU – Quarterly Threat Report December 2026](https://www.iru.com/blog/quarterly-threat-report-december-2026)
- [DataCamp / Yahoo Finance – Enterprise AI Training Report 2026](https://finance.yahoo.com/technology/ai/articles/2026-datacamp-platform-report-openai-140000631.html)
- [Forbes – AWS Ends 2026 With A Comeback](https://www.forbes.com/sites/janakirammsv/2026/12/14/aws-ends-2026-with-a-comeback-and-enters-2027-with-a-clean-ai-strategy/)
- [BigGo Finance – Google Opens Enterprise AI Agents](https://finance.biggo.com/news/9f56c112-601d-470d-9f4c-88c78be8c691)
- [Fox News – Dario Amodei / Anthropic 60 Minutes](https://foxnews.com/live-news/ai-news-models-safety-anthropic-12-14-26)
