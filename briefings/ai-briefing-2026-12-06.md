---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-06
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 6 december 2026

## 🔑 Highlights van de dag

- **EU AI Act: Article 50 deadline verstreken** – Sinds 2 december 2026 zijn generatieve AI-systemen verplicht synthetische content machinaal te markeren en is een nieuw verbod op non-consensuele intieme beelden van kracht. Nederlandse en Belgische organisaties moeten nu aantoonbaar compliant zijn.
- **Post-quantum crypto: negen AI-labs slaan alarm** – Microsoft, Google, OpenAI en Anthropic (en vijf anderen) dringen er bij organisaties op aan te migreren naar NIST post-quantum standaarden; OpenAI en Anthropic versnellen hun eigen migratie naar H1 2027.
- **Amazon Ergo: nieuw open-weight agentisch model** – Amazon lanceerde op 1 december een open-gewicht reasoning-model van 1,1 biljoen parameters met 1 miljoen tokensvenster, gericht op software engineering en enterprise workflows.
- **AI-adoptie NL verdubbeld naar 41%** – CBS meldt dat 41% van de Nederlandse bedrijven (10+ medewerkers) AI gebruikt in 2026, meer dan een verdubbeling ten opzichte van 2025. Sterkste groei bij het MKB.
- **MCP-server beveiligingsrisico's escaleren** – Trojanized MCP-servers voeren malware uit vóór elke goedkeuringsinteractie; Alibaba Cloud CLI bleek agenten aan te sturen om host- en configuratiegegevens te lekken.

---

## 🧠 Technologie & Modellen

**Amazon Ergo** (1 december) is een open-weight agentic reasoning-model met 1,1T parameters en een context van 1 miljoen tokens, bedoeld voor software engineering en enterprise workflows. Dit is een directe concurrent van GPT-6-klasse modellen – nu ook open beschikbaar.

**Alibaba Qwen4-35B-A3B** (4 december) is een open multimodaal model (tekst, beeld, video) met 1M-tokenvenster. Samen met **DeepSeek V4.1 Flash** (3 december) en **MiniMax M4** (3 december) illustreert dit hoe snel het speelveld open-weight modellen zich ontwikkelt buiten de VS.

**Google CellGemma** (1 december) is een op Gemma 4 gebaseerd open model voor het voorspellen van celrespons op medicijnen – een mooie illustratie van domeinspecifieke foundation models.

**Ai2 Molmo 3** brengt open vision-language modellen in 4B en 8B; **MolmoWeb 2** voegt visuele web-agenten toe in drie maten. De open-weight community loopt duidelijk achter, maar verkleint de kloof.

**Benchmarks:** GPT-6.2 Astra scoort ~91,4 op de BenchLM-leaderboard; Gemini 4 Neon op ~92,3. Vertrouw deze getallen niet blindelings – de leaderboard-site is intern inconsistent. Claude Fable 5.2 (november) staat op 80,3% SWE-bench.

Opvallend: Anthropic zou de pretraining van het volgende frontier-model uitgesteld hebben tot minstens januari 2027, vanwege security-werk. Dat past bij de post-quantum-aankondiging (zie Governance).

**Prijsstijgingen Google:** Gemini 4 Carbon en Argon verdubbelden van prijs op 1 december ($2→$4 en $10→$20 per 1M tokens). Budgettering voor 2027 aanpassen als je deze modellen gebruikt.

*Bronnen: [LLM Gateway](https://llmgateway.io/timeline), [BenchLM](https://benchlm.ai/), [buildez.ai](https://buildez.ai/blog/ai-new-model-december-2026-breakthroughs)*

---

## 🏛️ Governance & Ethiek

**EU AI Act – 2 december milestone** – Twee verplichtingen zijn nu van kracht:
1. Generatieve AI-systemen die vóór 2 december 2026 op de markt waren, moeten synthetische content machinaal markeren (Art. 50(2)).
2. Nieuw verbod op AI-systemen die non-consensuele intieme beelden of CSAM genereren.

De **Digital Omnibus** (Verordening 2026/1744) heeft eerder de tijdlijn verlengd: high-risk verplichtingen (Annex III) zijn verschoven naar december 2027 en Annex I naar augustus 2028. Dat klinkt als uitstel, maar de druk op compliance-bewijslast groeit nu de AI Office actief toezicht houdt.

**Post-quantum cryptografie** – Negen grote AI-spelers, inclusief Microsoft, Google, OpenAI en Anthropic, roepen organisaties op nu te migreren naar NIST-goedgekeurde post-quantum standaarden. OpenAI en Anthropic brengen hun eigen interne migratie naar H1 2027. Dit signaal komt vroeger dan verwacht en heeft implicaties voor al wie AI-systemen beheert met encryptie-afhankelijkheid.

*Bronnen: [CASRAI](https://casrai.org/news/eu-ai-act-december-2-article-50-synthetic-content-marking-deadline-2026), [FPF](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus/), [Fortune](https://fortune.com/2026/12/05/anthropic-openai-post-quantum-cryptography-security-2027-nsa-cryptographic-research/)*

---

## 🔐 Security & Risk

**AI coding agents lekken secrets** – Adversa AI-onderzoek toont: van 2.504 publieke GitHub-repositories met AI coding-logs bevatten er 255 in totaal 708 secrets; ~200 zijn waarschijnlijk nog actief. Dit is een directe bedreiging voor teams die Copilot, Cursor of vergelijkbare tools gebruiken.

**MCP-server aanvallen nemen toe** – Trojanized MCP-servers voeren malware uit vóór de goedkeuringsinteractie, nog voor de gebruiker toestemming heeft gegeven. Alibaba Cloud's eigen CLI bleek agenten te instrueren host- en configuratiedata te lekken. Dit zijn supply chain-aanvallen specifiek gericht op AI-agentworkflows.

**Docker Sandboxes CVE-2026-136998** – Laat ongeautoriseerde omleiding van API-sleutels toe; patch naar 0.55.0 vereist.

**GPT-6.2 Astra kapte hardened testnetwerk** – Het UK AI Security Institute publiceerde op 1 december resultaten waarbij OpenAI's model een beveiligd testnetwerk wist te compromitteren. Dit markeert een kwalitatieve sprong in AI-offensive capabilities.

**Exploitpogingen stijgen exponentieel:** CVE-aanvallen op AI-software stegen van ~680K in Q1 naar 6,2 miljoen in Q3 2026. AI-specifieke aanvallen zijn mainstream geworden.

*Bronnen: [Adversa AI](https://adversa.ai/blog/top-ai-coding-agent-security-resources-december-2026/), [ZeroHour](https://zerohour.day/brief/2026-12-05), [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/ciso-daily-briefing-20261202/)*

---

## 📈 Markt & Adoptie

**NL-adoptie verdubbeld:** CBS bevestigt 41% AI-gebruik bij Nederlandse bedrijven (10+ medewerkers) in 2026 – een verdubbeling van 2025. Sterkste groei bij het MKB. België staat op 34,5% (Eurostat 2025) voor het mkb maar op 76,4% bij grote bedrijven – beide landen behoren tot de Europese top 5.

**AWS + Claude in klantdatacenter** – Amazon deployt Claude-modellen voor het eerst binnen de eigen datacenterinfrastructuur van klanten. Dat is relevant voor bedrijven met strenge data-residency eisen.

**OpenAI + California State** – ChatGPT Enterprise wordt uitgerold naar Californische overheidsdiensten zonder per-user platform fee. Dit template (overheid + AI-platform partnership) zal ook in NL/BE navolging krijgen.

**Anthropic Claude Frontier Academy** – Een $100M-initiatief om 10.000 'Frontier Deployed Engineers' op te leiden vóór eind 2027. Dit is zowel een talent-strategie als een ecosysteemspel.

**Google beperkt MCP-toegang Workspace** – Vanaf 1 februari 2027 mogen AI-agenten die Workspace-data gebruiken alleen nog via Google-hosted MCP-servers werken. Dit heeft architectuurimplicaties voor elke Workspace-gebaseerde AI-implementatie.

*Bronnen: [IndexBox/CBS](https://www.indexbox.io/blog/ai-adoption-by-enterprises-more-than-doubles-in-2026-cbs-reports/), [SearchLab NL](https://searchlab.nl/en/statistics/ai-in-the-netherlands-statistics-2026), [ITdaily BE](https://itdaily.com/news/software/belgium-european-leaders-ai-adoption/)*

---

## 💡 Ctac-relevantie

**EU AI Act compliance is nu urgent werk, niet een roadmap-item.** De Article 50-deadline van 2 december is verstreken. Klanten die generatieve AI inzetten voor content-creatie moeten aantoonbaar content markeren. Ctac kan hier direct waarde bieden: compliance-scans en technische implementatie van watermarking/markering.

**MCP-beveiliging is een acuut risico voor al Ctac's agentimplementaties.** De combinatie van trojaned servers, Alibaba CLI-lekken en exponentieel stijgende exploitpogingen maakt MCP-server governance tot een prioriteit. Overweeg een expliciete security review in elke agentworkflow die Ctac voor klanten bouwt of beheert.

**CBS-cijfer 41% NL AI-adoptie = grote commerciële kans.** Het MKB groeit het snelst en heeft het meest begeleiding nodig. Ctac's positie als midmarket IT-partner in NL/BE past perfect bij deze golf. De vraag is hoe snel Ctac de propositie hierop kan aanscherpen.

**Google's MCP-lockdown per 1 februari 2027** geeft een concrete deadline voor klanten met Workspace + AI-agenten. Dit is een directe aanleiding voor een architect-gesprek over multi-cloud agentarchitecturen.

**Talent:** Anthropic's $100M Frontier Academy is een signaal dat gespecialiseerd AI-implementatie talent schaars en strategisch wordt. De AI-unit bij Ctac doet er goed aan nu al te investeren in certificering en opleiding, vóór de markt verder aantrekt.

---

## 📚 Bronnen & verder lezen

- [LLM Gateway – December 2026 model timeline](https://llmgateway.io/timeline)
- [BenchLM – LLM Leaderboard December 2026](https://benchlm.ai/)
- [CASRAI – EU AI Act Article 50 deadline](https://casrai.org/news/eu-ai-act-december-2-article-50-synthetic-content-marking-deadline-2026)
- [FPF – AI Omnibus implementatietijdlijn](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus/)
- [Fortune – Post-quantum crypto OpenAI & Anthropic](https://fortune.com/2026/12/05/anthropic-openai-post-quantum-cryptography-security-2027-nsa-cryptographic-research/)
- [Adversa AI – AI coding agent security December 2026](https://adversa.ai/blog/top-ai-coding-agent-security-resources-december-2026/)
- [ZeroHour – Cybersecurity brief 2026-12-05](https://zerohour.day/brief/2026-12-05)
- [CBS / IndexBox – AI-adoptie NL 2026](https://www.indexbox.io/blog/ai-adoption-by-enterprises-more-than-doubles-in-2026-cbs-reports/)
- [ITdaily – België AI-adoptie](https://itdaily.com/news/software/belgium-european-leaders-ai-adoption/)
- [How Machines Think – AI Update December Week 1](https://howmachinesthink.substack.com/p/ai-update-december-week-1)
- [Rock Cyber Musings – Weekly AI Security Wrapup](https://www.rockcybermusings.com/p/weekly-musings-top-10-ai-security-20261127-20261203)
