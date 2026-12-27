---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-18
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 18 december 2026

## 🔑 Highlights van de dag

- **Google Gemini-agent nu wereldwijd beschikbaar** – De Gemini-assistent voor werk (Gmail, Agenda, Drive, Photos, bellen) is uitgerold buiten de VS. Dit is de meest significante enterprise-stap van Google dit kwartaal.
- **Anthropic herziet risicoschaal AI-R&D** – Waar catastrofaal risico van geautomatiseerd AI-onderzoek eerder als "laag" werd geclassificeerd, staat het nu op "onzeker". Een opvallende en zeldzame beleidswijziging van een frontier-lab.
- **EU AI Act nieuw verbod van kracht** – Sinds 2 december 2026 gelden twee nieuwe verboden uit Artikel 5: non-consensuele intieme beeldgeneratie en AI-gegenereerd CSAM. De markeerplicht-overgangsperiode is ook gesloten.
- **Rechtszaken van staten VS tegen grote AI-labs** – Een bipartisane coalitie van state attorneys general daagt OpenAI, Anthropic, Google, Meta en anderen voor de rechter en eist nieuwe veiligheidsmaatregelen.
- **Cryptografie onder druk** – Onderzoekers van OpenAI en Anthropic rapporteerden wiskundige zwaktes in veelgebruikte cryptografie. Anthropic reageerde met een verbod op cryptografie-onderzoek door Claude.

---

## 🧠 Technologie & Modellen

**Google** had de drukste releaseweek. Gemini Live Duplex 1 is Googles eerste full-duplex spraakmodel, terwijl Gemini Live 1 nu 70+ talen ondersteunt. De Gemini-agent voor werk is globaal uitgerold met agenda, e-mail en belintegratie. Gemini Titanium is gelanceerd als een frontier-model voor cyberverdediging, beschikbaar voor een geselecteerde groep partners. API-prijzen voor Gemini 4 gingen op 11 december met 25% omhoog.
*(Bronnen: [The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-16-2026/), [HelloGrowth AI](https://hellogrowth.ai/en/blog/ai-news-december-2026))*

**OpenAI** bracht GPT-6.3 Astra uit op 11 december: het vlaggenschipmodel verwerkt audio en video nativo, is geschikt voor langdurige taken en draait via de bestaande API-prijs. De Skydive-agent zou meer dan 10x sneller zijn dan de huidige computergestuurde modus. Uit Opeanai's enterprise adoption rapport: leading organisaties gebruiken 7x vaker agents voor browser- en computertaken.
*(Bron: [AGI Hunt](https://agihunt.info/en/daily/2026-12-17))*

**Anthropic** zette Claude Duet – haar werkagenttool – uit de research preview. Claude Opus 5.5 en Sonnet 5.5 zijn nu door admins in te schakelen op Google Cloud. Er zijn ook rapporten over een investering van $17 miljard in Nvidia-chips, maar dit is onbevestigd.
*(Bron: [Signal Drifts](https://signaldrifts.substack.com/p/this-week-in-ai8-dec-7-dec-13-2026))*

**ByteDance** lanceerde Seedance 2.6 (en Flash-variant) videomodellen op 16 december, nog zonder API-toegang. DeepSeek bracht een V4.1-Flash update uit (14 december), zonder prijswijziging.
*(Bron: [BeevR](https://beevr.ai/blog/ai-model-releases-december-2026))*

---

## 🏛️ Governance & Ethiek

**EU AI Act** – Per 2 december 2026 zijn twee nieuwe verboden uit Artikel 5 van kracht: AI die non-consensuele intieme beelden genereert (nudifiers) en AI-gegenereerd kindermisbruikmateriaal. De markeerplicht (Article 50(2)) voor generatieve systemen die vóór augustus 2026 op de markt waren, is nu ook afgesloten. Hoge-risico-verplichtingen voor autonome Annex III-systemen zijn uitgesteld naar december 2027. Er is nog geen bevestigde boete uitgedeeld.
*(Bronnen: [BrightDefense](https://www.brightdefense.com/news/eu-ai-act-delay-keeps-2026-compliance-pressure/), [BernitsasLaw](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027))*

**VS** – State attorneys general spanden een bipartisane rechtszaak aan tegen OpenAI, Anthropic, Google, Meta, SpaceX en Chinese AI-bedrijven, met als doel afdwinging van nieuwe veiligheidsverplichtingen. Microsoft-president Brad Smith riep het Congres op een federale AI-veiligheidswet aan te nemen vóór medio 2027. De vrijwillige deadline voor OpenAI, Alphabet, Meta en Anthropic (veiligheidsafspraken) loopt op 31 december 2026 af.
*(Bronnen: [NPR](https://npr.org/2026/12/16/nx-s1-6080100/state-lawsuits-ai-safety-openai-anthropic), [InfoTech](https://www.infotech.com/software-reviews/vendor-technology-notes/big-5-ai-vendor-roundup-week-of-december-7-2026))*

---

## 🔐 Security & Risk

**Cryptografie-alarm** – Op 5 december meldden onderzoekers van OpenAI en Anthropic wiskundige zwaktes in veelgebruikte internetcryptografie. Geen directe gebroken RSA-implementaties gerapporteerd, maar Anthropic reageerde proactief door Claude te verbieden cryptografie-gerelateerd onderzoek uit te voeren.
*(Bron: [Signal Drifts](https://signaldrifts.substack.com/p/this-week-in-ai8-dec-7-dec-13-2026))*

**CVE in AI Guardrails** – F5 meldde een server-side request forgery kwetsbaarheid (CVE-2026-144435) in AI Guardrails en AI Red Team. CISA voegde deze toe aan de Known Exploited Vulnerabilities catalog op 9 december.

**Agentic security** – 81% van de ondervraagde bedrijven meldde agent-gerelateerde beveiligingsincidenten, 59% meerdere keren. CISA waarschuwde ook voor het gebruik van AI-aanvalsframeworks (ARTEX, CAIRN, PentAGI) door dreigingsactoren. Anthropic rapporteerde dat er intern ~43.000 agents gelijktijdig draaien – ver meer dan het personeelsbestand van ~5.300 medewerkers.
*(Bronnen: [AI Weekly Security](https://aiweekly.co/recap/ai-security-fall-2026), [SentinelOne](https://www.sentinelone.com/cybersecurity-101/data-and-ai/ai-security-risks/))*

---

## 📈 Markt & Adoptie

Google verhoogde Gemini 4 API-prijzen met 25%. De mondiaal uitgerolde Gemini-agent voor work (Workspace) is daarmee nu ook betaald beschikbaar voor enterprise. Anthropic breidt Claude uit naar Microsoft Outlook en heeft QuickBooks geïntegreerd via een samenwerking met Intuit. OpenAI toont in zijn enterprise-rapport dat koplopende organisaties agents 7x vaker inzetten voor computer- en browsertaken dan gemiddelde bedrijven – een steeds groter adoptiekloof.
*(Bronnen: [HelloGrowth AI](https://hellogrowth.ai/en/blog/ai-news-december-2026), [InfoTech](https://www.infotech.com/software-reviews/vendor-technology-notes/big-5-ai-vendor-roundup-week-of-december-7-2026))*

---

## 💡 Ctac-relevantie

Drie zaken vragen directe aandacht:

1. **EU AI Act compliance – nu actief.** De verboden zijn ingegaan; hoge-risico verplichtingen zijn uitgesteld maar de druk neemt toe. Ctac-klanten in overheid en finance die generatieve AI inzetten, moeten nu de markeerplicht en verboden toetsen. Dit is een concrete dienstverlening die Ctac kan aanbieden als AI-compliance scan.

2. **Agentische adoptie-kloof wordt zichtbaar.** De 7x-factor van OpenAI en Anthropic's eigen schaal (43.000 agents intern) zijn signalen dat koplopende organisaties ver voorliggen. Ctac's AI-unit doet er goed aan concrete agentic workflows te demonstreren naar klanten – niet als toekomstvisie maar als huidig verschil.

3. **Cryptografie-risico vraagt communicatie naar klanten.** Het nieuws over kwetsbaarheden in cryptografie via AI-modellen is nog diffuus, maar raakt klanten in finance en overheid direct. Ctac kan proactief een positionering formuleren rond veilig AI-gebruik in cryptografie-gevoelige contexten.

---

## 📚 Bronnen & verder lezen

- [The Neuron – AI Today December 16](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-16-2026/)
- [AGI Hunt – Daily December 17](https://agihunt.info/en/daily/2026-12-17)
- [HelloGrowth AI – AI News December 2026 timeline](https://hellogrowth.ai/en/blog/ai-news-december-2026)
- [Signal Drifts – This Week in AI #8 (Dec 7–13)](https://signaldrifts.substack.com/p/this-week-in-ai8-dec-7-dec-13-2026)
- [BeevR – AI Model Releases December 2026](https://beevr.ai/blog/ai-model-releases-december-2026)
- [NPR – States sue AI labs over catastrophic risks](https://npr.org/2026/12/16/nx-s1-6080100/state-lawsuits-ai-safety-openai-anthropic)
- [BrightDefense – EU AI Act December 2026](https://www.brightdefense.com/news/eu-ai-act-delay-keeps-2026-compliance-pressure/)
- [BernitsasLaw – EU AI Act 2026 overview](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027)
- [AI Weekly – AI Security Fall 2026](https://aiweekly.co/recap/ai-security-fall-2026)
- [SentinelOne – AI Security Risks 2026](https://www.sentinelone.com/cybersecurity-101/data-and-ai/ai-security-risks/)
- [InfoTech – Big 5 AI Vendor Roundup Dec 7](https://www.infotech.com/software-reviews/vendor-technology-notes/big-5-ai-vendor-roundup-week-of-december-7-2026)
- [SixSix AI – Briefing December 16](https://sixsixai.com/news/2026-12-16-ai-news/)
