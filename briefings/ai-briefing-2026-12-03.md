---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-03
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 3 december 2026

## 🔑 Highlights van de dag

- **Amazon Ergo:** Amazon lanceert zijn eerste eigen open-weight model (1,1 biljoen parameters), specifiek ontworpen voor langlopende agentische taken — een directe aanval op de enterprise agent-markt die tot nu toe Microsoft en OpenAI domineerden.
- **EU AI Act handhaving:** Het verbod op AI-'nudification' apps en AI-gegenereerd CSAM is per 2 december 2026 van kracht; ook de transparantiegenade­termijn voor bestaande systemen (artikel 50(2)) liep gisteren af.
- **Canada offline na AI-aanvallen:** De Canadese overheid overweegt overheidsdiensten tijdelijk offline te halen na gerichte cyberaanvallen waarbij AI-hacktools zijn ingezet — een harde wake-upcall voor overheidssectoren wereldwijd.
- **Claude on-premises via AWS:** AWS maakt Anthropic Claude voor het eerst beschikbaar in de eigen datacenters van enterprise klanten — een gamechanger voor sectoren met strenge data-residency-eisen (zorg, overheid, finance).
- **Character.AI failliet:** Ooit gewaardeerd op meer dan $1 miljard, wil het bedrijf data van 21 miljoen gebruikers verkopen voor slechts $10 miljoen — een alarmerend precedent voor gebruikersdataprivacy bij AI-startups.

---

## 🧠 Technologie & Modellen

**Amazon Ergo** (1 dec.) is Amazon's eerste open-weight model en direct de grootste: 1,1 biljoen parameters, ontworpen voor langdurige agenttaken. Het draait op Amazon's eigen Trainium3-chips en is compatibel met SGLang en vLLM voor zelfgehoste inference. Dit is strategisch relevant omdat Amazon hiermee niet alleen Nvidia-afhankelijkheid vermindert, maar ook de enterprise agent-markt betreedt met een model dat klanten volledig zelf kunnen hosten. De open-weight aanpak is bewust gekozen: enterprise 'exhaust' (bedrijfsgevoelige data die in modellen terechtkomt) is een centraal bezwaar bij closed-source modellen. ([TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/))

**OpenAI Dots-agent** (2 dec.) is nu beschikbaar voor ChatGPT Plus-abonnees. Dit markeert de verdere democratisering van agentic AI buiten de API-laag. OpenAI introduceerde daarnaast GPT-6.2 Astra en Sol als nieuwste releases, met aanzienlijk lagere tokenprijzen ten opzichte van de vorige generatie. ([TechCrunch](https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/))

**Claude voor Apple Watch** is nu gratis beschikbaar voor alle Anthropic-abonnementen, inclusief de vrije laag — een signaal dat de race om ambient AI-toegang (voice, wearables) volop gaande is. ([TechCrunch](https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch/))

**Agentic multimodale benchmarks:** Recente papers (Agentic-MME, VTC-Bench, StudioBench) tonen aan dat frontier models nog ver verwijderd zijn van menselijk niveau op complexe agenttaken. Gemini 3 Pro scoort 56% op Agentic-MME, maar slechts 23% op het hoogste moeilijkheidsniveau. Realistische verwachtingen over autonome AI-agents blijven geboden. ([arXiv](https://arxiv.org/abs/2604.03016), [HuggingFace](https://huggingface.co/papers/2604.03016))

---

## 🏛️ Governance & Ethiek

**EU AI Act – verbod in werking** (2 dec.): Het verbod op AI-systemen die niet-consensuele naaktbeelden genereren en CSAM produceren is per gisteren van kracht. Boetes kunnen oplopen tot €35 miljoen of 7% van de wereldwijde jaaromzet. Tegelijkertijd sloot de transparantie-graceperiode voor bestaande systemen: wie vóór 2 augustus 2026 al op de markt was, moest uiterlijk gisteren voldoen aan artikel 50(2) etiketteringsplicht voor AI-gegenereerde content. ([EC Digital Strategy](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply), [AI Act tracker](https://artificialintelligenceact.eu/implementation-timeline/))

**Bernie Sanders / AI National Emergency** (2 dec.): De Amerikaanse senator riep AI uit tot nationale noodsituatie en drong aan op een pauze van frontier-AI-ontwikkeling. Opvallend: Dario Amodei (Anthropic), Sam Altman en Greg Brockman (OpenAI) spraken zich eerder deze week ook uit voor een vertraging in de race naar frontier AI. Dit is geen marginaal geluid meer. ([TechCrunch](https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity/))

**Nvidia CEO Jensen Huang** getuigde 12 uur in een gesloten zitting voor het Huis van Afgevaardigden en erkende chipomleiding naar China. Hij staat donderdag ook voor de Senaatscommissie. Dit heeft directe implicaties voor AI-chipbeleid en exportrestricties. ([TechCrunch](https://techcrunch.com/2026/12/02/nvidia-ceo-jensen-huangs-hearing-in-a-word-yikes/))

---

## 🔐 Security & Risk

**Canada – AI-aangedreven overheidshacks** (1 dec.): De Canadese overheid overweegt diensten tijdelijk offline te halen na gerichte cyberaanvallen waarbij aanvallers aantoonbaar AI-tools hebben ingezet om kwetsbaarheden sneller te vinden en te exploiteren. Griekenland onderzoekt eveneens een vermoedelijke Chinese staatshack. Dit bevestigt een trend: AI-augmented cyberaanvallen comprimeren de responstijd voor defenders dramatisch. ([TechCrunch](https://techcrunch.com/2026/12/01/canada-may-take-some-public-services-offline-following-ai-powered-hacks-on-government-departments/))

**Character.AI dataverkoop** (1 dec.): Het failliete bedrijf wil conversatiedata, IP-adressen, locatiemetadata en interne risicobeoordelingen van 21 miljoen Amerikaanse gebruikers veilen voor $10 miljoen. Tweeënveertig staatsadvocaten-generaal proberen de verkoop te blokkeren. Dit is een alarmerend precedent: gebruikersdata van AI-chatbots kan bij faillissement een actief worden. ([TechCrunch](https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/))

**Trend:** Het aantal AI-gerelateerde incidenten steeg van 2.700 in 2024 naar meer dan 4.600 in de eerste acht maanden van 2026. Open-source AI-pentesttools worden actief misbruikt door staatshackers en cybercriminelen.

---

## 📈 Markt & Adoptie

**AWS + Anthropic Claude on-premises** (2 dec.): Enterprise klanten kunnen Claude nu voor het eerst draaien in hun eigen datacenter. Dit doorbreekt een van de grootste bezwaren voor adoptie in zwaar gereguleerde sectoren (zorg, overheid, finance) waar data de organisatie niet mag verlaten. ([TechCrunch](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/))

**Marktaandeel enterprise AI:** Volgens Ramp-data (augustus 2026) heeft Anthropic 43,5% van enterprise AI-uitgaven, OpenAI 39,7%, Google slechts 6%. Microsoft domineert volgens Gartner in enterprise-brede adoptie dankzij het ecosysteem. Microsoft Copilot is recentelijk uitgebreid met coding- en agentmogelijkheden. ([CIO Dive](https://www.ciodive.com/news/microsoft-google-rule-ai-market-enterprises/808311/), [VentureBeat](https://venturebeat.com/ai/microsoft-ai-chief-says-company-was-set-free-from-openai-to-pursue-superintelligence))

**Eon raises $250M** (1 dec.): AI-datastartup Eon, gespecialiseerd in backup/herstel met AI-ready context, haalde $250 miljoen op bij een waardering van $7 miljard. Signaal: de markt voor AI-infrastructuur rondom data (kwaliteit, lineage, context) trekt steeds grotere investeringen. ([TechCrunch](https://techcrunch.com/2026/12/01/ai-data-startup-eon-raises-250m-at-7b-valuation))

---

## 💡 Ctac-relevantie

**On-premises Claude via AWS** is een directe propositiekans: Ctac's klanten in de publieke sector en zorg hebben lang geaarzeld vanwege data-residency-eisen. Nu Claude on-premises beschikbaar is, vervalt dat bezwaar. Ctac kan hier als AWS-partner de implementatie en compliance-begeleiding op pakken — nu bewegen, vóór de grotere systeemintegrators.

**EU AI Act deadlines zijn nu actueel:** De transparantieplicht voor bestaande AI-systemen was gisteren (2 december 2026). Klanten die Ctac heeft geholpen met AI-implementaties moeten nu gecontroleerd zijn — dit is een uitstekend moment voor een compliance-check als dienst, met perspectief op de volgende deadlines (high-risk Annex III: december 2027).

**Amazon Ergo en open-weight trend:** De komst van een open-weight 1T-parametermodel van Amazon versterkt het argument voor self-hosted AI bij enterprise klanten. Ctac kan dit positioneren als alternatief voor afhankelijkheid van closed-source API's, zeker bij klanten met strenge data-eisen.

**Security is nu een must-have:** De Canadese overheidshacks en de groei van AI-pentesttools laten zien dat AI-beveiliging geen nice-to-have meer is. Ctac's AI-propositie moet expliciet een security-laag bevatten — denk aan prompt injection-audits, model access governance en incident response voor AI-systemen.

---

## 📚 Bronnen & verder lezen

- [Amazon Ergo open-weight model – TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
- [OpenAI Dots agent rollout – TechCrunch](https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/)
- [AWS Claude on-premises – TechCrunch](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/)
- [Claude Apple Watch – TechCrunch](https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch/)
- [EU AI Act ban nudification apps – EC](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply)
- [EU AI Act implementatietijdlijn – artificialintelligenceact.eu](https://artificialintelligenceact.eu/implementation-timeline/)
- [Bernie Sanders AI national emergency – TechCrunch](https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-privacy/)
- [Nvidia Jensen Huang hoorzitting – TechCrunch](https://techcrunch.com/2026/12/02/nvidia-ceo-jensen-huangs-hearing-in-a-word-yikes/)
- [Canada AI-aangedreven hacks – TechCrunch](https://techcrunch.com/2026/12/01/canada-may-take-some-public-services-offline-following-ai-powered-hacks-on-government-departments/)
- [Character.AI dataverkoop – TechCrunch](https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/)
- [Enterprise AI marktaandeel – CIO Dive](https://www.ciodive.com/news/microsoft-google-rule-ai-market-enterprises/808311/)
- [Eon $250M funding – TechCrunch](https://techcrunch.com/2026/12/01/ai-data-startup-eon-raises-250m-at-7b-valuation)
- [Agentic-MME benchmark – arXiv](https://arxiv.org/abs/2604.03016)
