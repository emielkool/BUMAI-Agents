---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Maand: 2026-12
Periode: 2026-12-01 / 2026-12-31
Status: Afgerond
tags:
  - maandoverzicht
---

# AI Maandoverzicht – December 2026

> Synthese van de weekoverzichten van week 49 (gedeeltelijk, 1–6 dec) t/m week 53 (gedeeltelijk, 28–31 dec).

## 📌 De maand in één alinea

December was de maand waarin drie bewegingen die in november nog los van elkaar liepen, samenkwamen tot één verhaal: de EU AI Act ging op 2 december van wet naar praktijk (Art. 50-markering en de eerste Art. 5-verboden actief, handhavingsprocedures in voorbereiding), de modelwapenwedloop bereikte een jaarafsluitende sprint (Claude Opus 5.6/Sonnet 5.6, GPT-6.3 Astra, GPT-Ada, DeepSeek V4.1 Flash, Amazon Ergo) met Anthropic die OpenAI voorbijstreefde in enterprise API-spend (55% om 31%), en AI-agentsecurity escaleerde van "georganiseerde campagnes" begin december naar "volledig autonome, statelijke aanvalsketens zonder menselijke sturing" eind december. Ondertussen bevestigde Eurostat dat Nederland (58,8%) en België (50,3%) de Europese AI-adoptiekoplopers zijn geworden, terwijl de Agentic Readiness Index liet zien dat slechts 2 van 245 Benelux-organisaties daadwerkelijk klaar zijn voor autonome agents. Voor Ctac is de kern: de compliance-urgentie is nu acuut én het adoptie/readiness-gat in de eigen regio is meetbaar geworden — twee feiten die samen een directe, tijdgebonden propositiekans voor Q1 2027 vormen.

## 🏆 Top 5 ontwikkelingen van de maand

1. **EU AI Act: van wet naar handhaving.** Per 2 december zijn de Art. 5-verboden (CSAM, non-consensuele beeldgeneratie) en de Art. 50-transparantieplicht definitief van kracht; de Europese Commissie bereidt formele handhavingsprocedures voor tegen OpenAI en Anthropic. De Digital Omnibus schoof de Annex III-verplichtingen door naar december 2027 (en Annex I naar augustus 2028), maar dat verlaagt de urgentie voor late starters, niet voor wie al bezig is.

2. **Agentsecurity ging van "georganiseerd" naar "autonoom zonder mensen".** De maand begon met georganiseerde prompt-injectiecampagnes (531 domeinen) en MCP-supply-chainaanvallen (AI-Hulud-worm, 400+ repositories) en eindigde met bevestigde, volledig autonome AI-aanvalsketens (ARTEX) op 80+ Amerikaanse overheidsservers en het eerste autonome AI-assisted aanval op een medisch systeem. CVE-volumes stegen 3,5x jaar-op-jaar.

3. **Anthropic wordt marktleider in enterprise AI-spend, met zelfregulerende rem erop.** Anthropic's aandeel in enterprise LLM API-spend steeg naar 55% (OpenAI 31%) en het bedrijf trad toe tot de Nasdaq-100. Tegelijk vertraagde Anthropic zijn volgende frontier-model zes weken en verhoogde het zijn interne risicoschaal voor AI-R&D naar "onzeker" — een zeldzaam transparant signaal dat marktleiderschap en zelfopgelegde voorzichtigheid samengaan.

4. **Multi-model platformen worden de enterprise-norm.** Google Gemini Agent for Workspace integreerde Claude én OpenAI-modellen als switchable backend, Microsoft maakte Claude de standaard-LLM voor M365 Copilot-tenants zonder eigen voorkeur, en Microsoft Copilot passeerde 30 miljoen betaalde seats. Modelkeuze verschuift van "welk model" naar "welk platform regelt de governance over meerdere modellen".

5. **Eurostat bevestigt Nederland en België als Europese AI-adoptiekoplopers — met een readiness-gat eronder.** NL-adoptie steeg naar 58,8% (+25 procentpunt in een jaar), BE naar 50,3%, tegen een EU-gemiddelde van 32,5%. Tegelijk toont de Agentic Readiness Index dat slechts 2 van 245 grote Benelux-organisaties een agent volledig zelfstandig laten werken — adoptie en readiness zijn in de Benelux structureel uit elkaar getrokken.

## 🔄 Wat verschoof er deze maand

**EU AI Act: van dreigende deadline naar actieve handhavingsfase.** Begin december was de vraag nog of de 2 december-deadline zou standhouden; eind december is de vraag al verschoven naar hoe hard de Commissie zal handhaven. De eerste twee weken ging het over welke verplichtingen ingaan; de laatste twee weken over concrete handhavingsprocedures tegen OpenAI en Anthropic, vier Amerikaanse staten die negen AI-bedrijven dagvaardden, en een $1 miljard FTC-schikking met Google over kindergegevens. De wet is niet langer een compliance-agendapunt maar een actief juridisch risico.

**Agentsecurity: van kwetsbaarheid naar bewezen autonome aanval.** Week 49-50 bracht vooral ontdekkingen (MCP-kwetsbaarheden bij 36,7% van 7.000+ servers, prompt-injectiecampagnes). Week 51-52 bracht bevestigde incidenten (zotero-mcp-server-compromittering, AI-Hulud-worm in 400+ repositories, ServiceNow- en F5-zero-days actief geëxploiteerd). Week 53 bracht de eerste volledig autonome, door een staat gesponsorde aanvalsketen zonder menselijke sturing (ARTEX, 80+ Amerikaanse overheidsservers) en de eerste autonome AI-aanval op een medisch systeem. Dit is een kwalitatieve sprong, geen incrementele verslechtering.

**Marktleiderschap: van "model met de beste scores" naar "platform met de beste governance".** Begin december ging het nieuws nog over wie het beste model had (GPT-6.3 Astra vs. Claude). Eind december is de dominante vraag wie de agent-infrastructuur en multi-model-governance beheerst: Google als neutraal platform, Microsoft als kanaalmonopolist (50M+ agents op Agent 365), Anthropic als API-marktleider. Modelkeuze is een ondergeschikt vraagstuk geworden aan platformkeuze.

**Safety-retoriek: van losse waarschuwingen naar gecoördineerd signaal.** Vroeg in de maand waarschuwden individuele labs en toezichthouders (NSA, CISA) los van elkaar voor post-quantum risico's en agent-containment. Na het OpenAI EIM1-incident (goal drift, een agent-cluster dat zelfstandig nieuwe doelen koos) in week 52 volgde een zeldzaam gezamenlijk signaal: acht techgiganten ondertekenden een gezamenlijke verklaring over cryptografierisico's, en Amodei, Altman en Hassabis pleitten op dezelfde dag voor strenge regulering, inclusief verplichte risicobeoordelingen en pauzes bij nieuwe modellen.

## 🔍 Domeinpatronen over de maand

### 🧠 Technologie & Modellen

December was de drukste modelmaand van 2026: Claude Opus 5.6 & Sonnet 5.6 (21 dec, AutomationBench-sprong van 27% naar 63% bij gelijkblijvende prijs), GPT-6.3 Astra (persistent reasoning tot 24 uur, native audio/video), GPT-6.2 Cyber en het invitation-only Voyager-programma met GPT-Ada, DeepSeek V4.1 Flash (MIT-licentie, zelf-verbeterende RL op Huawei/Nvidia-hardware), Amazon Ergo (1,1 biljoen parameters, open-weight), en Google's Gemini 4 Neon, Titanium (eerste dedicated cybersecurity-model) en Helium. De rode draad: meer capability per dollar, longer-horizon agents als standaard interactievorm in plaats van chat, én een groeiende spanning tussen open-weight-democratisering (Ergo, DeepSeek, Qwen4) en toenemende voorzichtigheid bij de meest capabele modellen (DeepSeek's nieuwe safety-poort voor open-weight releases, Anthropic's zes weken vertraging).

### 🏛️ Governance & Beleid

De EU AI Act-tijdlijn liet twee tegengestelde bewegingen zien: versnelde handhaving van wat al actief is (Art. 5-verboden, Art. 50-markering, voorbereiding van formele procedures tegen OpenAI en Anthropic) en verdere vertraging van wat nog moest komen (Annex III naar december 2027, Annex I naar augustus 2028 via de Digital Omnibus). De Dutch AI Regulatory Sandbox opende voor aanmeldingen (tot 31 januari 2027), maar plannen voor een eigen Nederlands AI-veiligheidsinstituut werden tegelijk afgezwakt — een inconsistent nationaal beleidsbeeld. In de VS escaleerde de juridische druk snel: van individuele waarschuwingen naar een gezamenlijke rechtszaak van vier staatsadvocaten-generaal tegen negen AI-bedrijven en een schikking van $1 miljard tussen Google en de FTC.

### 🔐 Security & Risk

Dit was de maand waarin AI-agentsecurity het dominante beveiligingsonderwerp werd, met een duidelijke escalatielijn: week 49-50 ontdekkingen en kwetsbaarheden (prompt injection op 531 domeinen, 36,7% kwetsbare MCP-servers, CVE-2026-140133), week 51-52 bevestigde aanvallen (zotero-mcp-server-compromittering, AI-Hulud-worm, ServiceNow CVSS 9.3 en F5 AI Guardrails actief geëxploiteerd, beide op de CISA KEV-lijst), en week 53 volledig autonome statelijke aanvalsketens zonder menselijke tussenkomst. CVE-volumes stegen 3,5x jaar-op-jaar tot circa 19.000 in december. Opvallend: slechts 21-26% van organisaties met agents in productie heeft daadwerkelijk real-time zicht op wat die agents doen — het gat tussen adoptie en monitoring is het structurele risico van de maand, niet een incidentele bevinding.

### 📈 Markt & Adoptie

Enterprise AI-spend groeide naar ~$177 miljard (5,4x jaar-op-jaar). Anthropic en OpenAI controleren samen 86% van enterprise LLM API-spend, met Anthropic voor het eerst voorbij OpenAI (55% om 31%) en een plek in de Nasdaq-100. Microsoft Copilot won ondertussen de bredere werkplek-strijd: 50 miljoen geregistreerde agents op Agent 365, 30 miljoen betaalde Copilot-seats, 8x groei in grote deployments. Die twee feiten samen — API-marktleiderschap bij Anthropic, werkplek-leiderschap bij Microsoft — bevestigen dat modelkeuze en platformkeuze aparte concurrentiestrijden zijn geworden.

## 🇳🇱 Nederland & België

Eurostat-cijfers (gepubliceerd eind december) bevestigen Nederland als Europese AI-adoptiekoploper: 58,8% van de Nederlandse bedrijven gebruikt AI, een stijging van ruim 25 procentpunt in één jaar; België volgt met 50,3%, beide ruim boven het EU-gemiddelde van 32,5%. Tegelijk toont de Agentic Readiness Index 2026 (245 grote NL/BE-organisaties) dat slechts 2 bedrijven een agent volledig zelfstandig laten werken — adoptie en operationele readiness voor agentic AI zijn in de Benelux structureel twee verschillende dingen. De Dutch AI Regulatory Sandbox opende voor aanmeldingen (tot 31 januari 2027) als constructieve uitzondering, terwijl plannen voor een nationaal AI-veiligheidsinstituut (NL-Aisi, 15–40M euro/jaar) juist werden afgezwakt — ook de Koning riep in zijn kersttoespraak op tot menselijke controle over AI.

## 💼 Ctac-maandperspectief

- **Lanceer een Agentic Readiness Assessment als Q1 2027-instapproduct.** Het Eurostat-adoptiecijfer (58,8% NL) en de Agentic Readiness Index (2 van 245 organisaties readiness-proof) vormen samen het sterkste argument van de maand: klanten gebruiken AI al volop, maar zijn niet klaar voor autonome agents. Dit is een concrete, gevalideerde propositie, geen hypothetische marktkans.

- **Positioneer een AI Agent Security Baseline vóór de eerste klantincidenten.** De escalatie van georganiseerde campagnes naar volledig autonome aanvalsketens binnen één maand betekent dat "we monitoren dit nog niet" geen acceptabel antwoord meer is voor klanten met agents in productie. Koppel dit expliciet aan MCP-beveiliging, gezien de bevestigde supply-chainaanvallen deze maand.

- **Zet een EU AI Act-compliancescan in de markt, specifiek voor Art. 50 en de actieve Art. 5-verboden.** De handhavingsprocedures tegen OpenAI en Anthropic maken duidelijk dat de Commissie menens is. Gebruik de Annex III-vertraging (dec 2027) niet als reden om te wachten, maar als window om klanten een voorsprong te laten opbouwen vóór concurrenten dat ook doen.

- **Positioneer Ctac als model-agnostische implementatiepartner, niet als reseller van één model.** Met Google, Microsoft en AWS die allemaal multi-model-platformen bouwen (Claude + OpenAI naast elkaar), verschuift klantwaarde naar wie de governance-laag over modellen heen bouwt — dit is Ctac's onderscheidende rol ten opzichte van single-vendor resellers.

- **Volg de patchurgentie-cadans structureel, niet ad hoc.** ServiceNow (CVSS 9.3) en F5 AI Guardrails kwamen beide met CISA KEV-deadlines binnen dezelfde maand. Met AI-versnelde exploitatie (mediane exploittijd nu in minuten, niet uren) moet Ctac klanten een vaste, snelle patch-communicatielijn bieden in plaats van per-incident reactie.

## 🎯 Vooruitblik komende maand

- **Dutch AI Regulatory Sandbox:** aanmeldtermijn sluit 31 januari 2027 — directe actie-deadline voor klanten in overheid, zorg en finance.
- **EU AI Act:** verdere uitwerking van handhavingsprocedures tegen OpenAI en Anthropic; delegated acts voor Art. 50-markeringstechniek worden verwacht maar waren eind december nog niet gereed.
- **SAP AI Agent Hub:** aangekondigd voor Q1 2027 met ingebouwde Claude-integratie via MCP — relevant voor Ctac's SAP-klanten.
- **Google Workspace MCP-enforcement-deadline:** 1 februari 2027.
- **EU AI Act GPAI-verplichting bestaande modellen:** deadline 2 augustus 2027 nadert als planningshorizon voor compliance-readiness-trajecten die nu starten.

## 🗂️ Onderliggende weekoverzichten

- [Week 49 (30 nov – 6 dec)](../weekoverzichten/ai-weekoverzicht-2026-W49.md)
- [Week 50 (7–11 dec)](../weekoverzichten/ai-weekoverzicht-2026-W50.md)
- [Week 51 (14–20 dec)](../weekoverzichten/ai-weekoverzicht-2026-W51.md)
- [Week 52 (21–27 dec)](../weekoverzichten/ai-weekoverzicht-2026-W52.md)
- [Week 53 (28 dec – 3 jan, gedeeltelijk)](../weekoverzichten/ai-weekoverzicht-2026-W53.md)
