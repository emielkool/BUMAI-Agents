---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-08
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 8 december 2026

## 🔑 Highlights van de dag

- **Quantum-aanval op cryptografie**: Anthropic en OpenAI luiden samen de noodklok over een mogelijke kwetsbaarheid in lattice-based post-quantum standaarden. Acht techreuzen — waaronder Google, Microsoft, AWS, Apple en Cloudflare — sloten zich aan bij een gezamenlijke verklaring volgend op een NSA-waarschuwing; kritieke systemen migreren vóór medio 2027.
- **EU AI Act mijlpaal (2 dec)**: Twee nieuwe verboden zijn in werking getreden: AI die niet-consensuele intieme beelden genereert en AI die CSAM produceert. Tevens verviel de overgangsperiode voor synthetisch-content-marking bij bestaande systemen — bedrijven die dat hebben gemist zitten nu al in overtreding.
- **Microsoft integreert Claude in M365 Copilot (9 dec)**: Vanaf morgen schakelt Microsoft voor organisaties die zelf geen voorkeur hebben ingesteld, Anthropic Claude in als standaard LLM binnen Microsoft 365 Copilot. Beheerders die dat niet willen, moeten vandaag nog actie ondernemen.
- **Google Gemini 4 Live in preview**: Real-time multimodale spraak- en vertaalassistent, beschikbaar via developer-preview en al verweven in Gemini-app, Translate en Meet. Kan pre-ordered worden voor een smartheidsbril (leverbaar 10 dec).
- **Nederlandse AI-adoptie boven EU-gemiddelde**: CBS registreerde 41% AI-adoptie onder Nederlandse bedrijven per november 2026 (EU-gemiddelde: ~20%), maar branchecommentaar waarschuwt dat slechts 5% van die organisaties aantoonbare waarde boekt.

---

## 🧠 Technologie & Modellen

**Google Gemini 4 Live** (beschikbaar in preview, 2 dec) is Googles eerste real-time multimodale assistent die tegelijk spraak, beeld en vertaling verwerkt — geïntegreerd in Translate, Meet en AI Studio. Interessant is dat Google het product ook koppelt aan hardware (smartheidsbril, in pre-order). Dit is Googles antwoord op OpenAI Realtime API en Anthropic voice-aanpak.

**Amazon Ergo** (1 dec) is een open-weights agentic reasoning-model, gericht op software-engineering- en enterprise-workflows. Voor IT-dienstverleners als Ctac is dit relevant: open-weights betekent dat klanten het on-premises kunnen draaien zonder afhankelijkheid van een cloudleverancier.

**Alibaba Qwen4-35B-A3B** (4 dec) voegt tekst, beeld én video samen in een open-weight model met een 1-miljoen-token contextvenster. Concurreert direct met Gemini's lange-context-aanbod. De Chinese open-source druk op westerse frontier labs neemt toe.

**OpenAI model-lifecycle**: GPT-5 en o3 verdwijnen uit de API op 11 december. Klanten met integra­ties op deze versies moeten nu actief migreren naar GPT-5.6 of nieuwer. Dit is een vrij agressief afschrijvingstempo; planning en versie­management worden voor enterprise-klanten steeds kritischer.

---

## 🏛️ Governance & Ethiek

**EU AI Act – 2 december** was een harde deadline. De twee nieuwe verboden (Art. 5(1)(ba) en (bb) via Digital Omnibus, Verordening EU 2026/1744) zijn van kracht. Ook de markerings­plicht voor synthetische content (Art. 50(2)) geldt nu voor álle aanbieders, ook voor systemen die vóór 2 augustus 2026 al op de markt waren.

Positief nieuws voor compliance-planning: Annex III high-risk verplichtingen zijn uitgesteld naar 2 december 2027, Annex I product-embedded systemen naar augustus 2028. Dit geeft organisaties meer ruimte, maar de huidige verbodsbepalingen gelden onverkort nu.

**Nederland** loopt goed mee: de implementatiewet voor de EU AI Act was in consultatie (afgerond juni 2026) en gaat later dit jaar naar de Tweede Kamer. Nederland kiest voor een gedecentraliseerd toezichtmodel in plaats van één AI-autoriteit.

---

## 🔐 Security & Risk

**Quantum-dreiging voor post-quantum standaarden**: Anthropic publiceerde vier onderzoekspapers die aantonen dat bepaalde lattice-cryptografieproblemen aanvalbaar zijn. NSA kwalificeerde dit als significant maar niet acuut. OpenAI en Anthropic versnellen gezamenlijk de migratie van kritieke systemen naar kwantum-resistente cryptografie vóór H1 2027. Voor organisaties die nu al implementeren: check of gehanteerde PQC-standaarden (CRYSTALS-Kyber, Dilithium) onderdeel zijn van het kwetsbaarheidsprogramma.

**AI coding agents lekken geheimen**: Onderzoek vond 708 gelekte secrets in 255 van 2.504 publieke GitHub-repos met chat­logs van AI-coderingstools — naar schatting ~200 nog geldig. Bovendien is een kritieke VS Code-kwetsbaarheid (CVE-2026-120779, CVSS 8.3) gedocumenteerd via een kwaadaardige MCP-server die met één klik een command uitvoert.

**Exploit-pogingen op AI-infra**: AWS-telemetrie meldt een stijging van 800% in aanvalspogingen op AI-infrastructuur (van 680K in Q1 naar 6,2M in Q3 2026). AI-systemen worden zelf aanvalsdoel.

---

## 📈 Markt & Adoptie

**Microsoft + Claude** (morgen 9 dec): Claude wordt de standaard-LLM in M365 Copilot voor tenants zonder expliciet model­beleid. Dit is een directe verdienste voor Anthropic en een signaal dat de relatie OpenAI–Microsoft niet exclusief is. Voor organisaties die M365 Copilot al uitrollen: nu model­beleid vaststellen.

**Anthropic domineert enterprise API-markt**: Menlo Ventures schat Anthropic's aandeel in enterprise LLM API-spending op 55% in 2026. (Let op: Menlo is investeerder in Anthropic — neem dit met enig voorbehoud.) Dat OpenAI's aandeel krimpt terwijl Claude dominant wordt, is een strategisch signaal voor vendor-selectie.

**AWS Bedrock on-premises**: Amazon biedt frontier models nu ook aan voor inzet binnen enterprise-datacenters. Dit verlaagt drempels voor regulated industries (zorg, finance, overheid) die geen data buiten eigen infra mogen verwerken.

**Nederland**: CBS-cijfers (nov 2026) tonen 41% AI-adoptie bij Nederlandse bedrijven — ver boven EU-gemiddelde. Toch waarschuwt branchekritiek dat waardecreatie achterblijft: bedrijven experimenteren, maar processen zijn nog zelden fundamenteel herontworpen.

---

## 💡 Ctac-relevantie

**Morgen actie voor M365-klanten**: Als Ctac klanten begeleidt bij Microsoft 365 Copilot-trajecten, moeten die klanten vóór 9 december een bewuste keuze maken over hun model­voorkeur. Dit is een directe aanleiding voor een gesprek over AI-governance en model­beleid binnen Microsoft-omgevingen.

**EU AI Act compliance is nu urgent**: De marking-plicht voor synthetische content en de nieuwe verboden gelden nu. Klanten die generatieve AI-producten aanbieden of inzetten in HR, marketing of klantenservice moeten hun systemen controleren — dit is een concreet advies­gesprek waard.

**Security is het nieuwe low-hanging fruit**: De combinatie van lekkende AI-coding-agents, kwetsbare MCP-servers en explosief toenemende aanvallen op AI-infra maakt een AI Security Review een makkelijk te positioneren dienst. Combineer dit met de quantum-cryptografie-discussie voor CISOs van grotere klanten.

**Open-weight modellen** (Ergo, Qwen4) maken on-premises AI voor regulated industries haalbaarder. Dit versterkt de propositie voor klanten die data niet naar de cloud mogen sturen — denk aan zorg en overheid.

---

## 📚 Bronnen & verder lezen

- [EU AI Act 2 december mijlpaal – CASRAI](https://casrai.org/news/eu-ai-act-december-2-article-50-synthetic-content-marking-deadline-2026)
- [EU AI Act Digital Omnibus: overzicht wijzigingen – Bernitsas Law](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027)
- [OpenAI & Anthropic versnellen encryptie-migratie – CNBC](https://cnbc.com/2026/12/06/openai-anthropic-accelerating-efforts-to-prevent-cryptography-attacks)
- [Anthropic & OpenAI: wat de NSA schrok – Inc.](https://www.inc.com/jason-aten/anthropic-and-openai-just-revealed-what-spooked-the-nsa/91447746)
- [Claude in Microsoft 365 Copilot – jazz.security](https://jazz.security/dlp-explained/dlp-basics/how-to-control-claude-and-openai-models-in-microsoft-365-copilot/)
- [AI coding agent kwetsbaarheden dec 2026 – Adversa AI](https://adversa.ai/blog/top-ai-coding-agent-security-resources-december-2026/)
- [CISO Daily Briefing 6 dec 2026 – Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/ciso-daily-briefing-20261206/)
- [AI-adoptie Nederland 2026 – Searchlab.nl](https://searchlab.nl/en/statistics/ai-in-the-netherlands-statistics-2026)
- [Nederlandse AI-adoptie: 95% gebruik, 5% waarde – First AI Movers](https://www.firstaimovers.com/p/ai-adoption-netherlands-sme-2026)
- [December 2026 AI model releases – BenchLeader](https://www.benchleader.com/releases)
- [Enterprise AI signalen december 2026 – UncoverAI](https://uncoverai.com/signals/2026/december)
