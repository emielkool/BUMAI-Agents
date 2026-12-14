---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Maand: 2026-11
Periode: 2026-11-01 / 2026-11-30
Status: Afgerond
tags:
  - maandoverzicht
---

# AI Maandoverzicht – November 2026

> Synthese van de weekoverzichten van week 44 (gedeeltelijk, 1 nov) t/m week 49 (gedeeltelijk, 30 nov).

## 📌 De maand in één alinea

November was de maand waarin drie parallelle bewegingen samenkwamen en elkaar versterkten: Anthropic ging naar de beurs en werd daarmee het eerste frontier-lab met een publieke notering ($1,76 biljoen bij sluiting, 6x overtekend), de EU AI Act-deadline van 2 december ging van "aankomend" naar "wet" met een machine-leesbare markeringsplicht en nieuwe verboden op NCII/CSAM, en AI-agent security ging van theoretische CVE's naar bevestigde aanvallen door statelijke actoren (Zwitserse NCSC, Chinese APT-zero-day via het Cairn-framework). Ondertussen daalden modelprijzen structureel terwijl de kwaliteit bleef stijgen — Gartner's uitspraak dat open modellen 90% van agentic werk voor een twintigste van de kosten kunnen doen, markeert een omslagpunt in de businesscase voor AI-inzet. De competitie verschoof zichtbaar van "wie heeft het beste model" naar "wie beheerst de infrastructuur- en governancelaag eronder" (Microsoft Agent 365, Google's MCP-mandaat, SAP's 1.000 agents). Voor Ctac is de kern: de deadline-gedreven compliance-kans is nu acuut geworden, en agent governance is niet langer een toekomstig adviesthema maar een dagelijks klantrisico.

## 🏆 Top 5 ontwikkelingen van de maand

1. **Anthropic naar de beurs en voorbij OpenAI in enterprise-marktaandeel.** De IPO (geprijsd op $83, gesloten op $97,17, $1,76 biljoen marktwaarde) maakt Claude een institutioneel gewaardeerd enterprise-product. Tegen eind november bevestigen Menlo Ventures/Ramp-cijfers dat Anthropic (43,8%) OpenAI (40,6%) voorbijstreeft in API-enterprise-omzet — een machtswisseling die een jaar geleden nog omgekeerd was.
2. **EU AI Act 2 december-deadline: van planning naar wet.** Wat begin november nog "drie weken weg" was, is nu een gepasseerde, gepubliceerde norm (Article 50-richtsnoeren C(2026)7702, 12 nov): markeringsplicht voor generatieve content en verboden op NCII/CSAM zijn sinds 2 december actief recht, met boetes tot €15 miljoen of 3% omzet.
3. **Agent security van CVE naar bevestigde statelijke aanval.** Het maandpatroon ging van losse kwetsbaarheden (Copilot RCE CVSS 9.6, EchoLeak, AgentCore account-takeover, LiteLLM CISA KEV) naar bevestigde incidenten: Zwitserse NCSC meldde de eerste aanvallen met AI-agents als aanvalsmiddel, en een Chinees-gelinkte actor liet een autonome agent zelfstandig een zero-day vinden (Cairn-framework) — zonder menselijke sturing.
4. **Prijscollaps bij gelijkblijvende of stijgende modelkwaliteit.** Fable 5.2 (20% goedkoper, 1M-token context), Meta Muse Ember ($0,10/M tokens), Microsoft MAI Code 2 (96% van Opus 5.5-prestaties voor 5% van de prijs) en Gartner's 90%-voor-een-twintigste-stelling bevestigen samen dat modelkeuze nu een bedrijfseconomische TCO-vraag is geworden, geen technische.
5. **Infrastructuur- en governancelaag wordt het nieuwe slagveld.** Microsoft Agent 365 ging live (uit preview, 25 nov), Google kondigde een MCP-mandaat voor Workspace aan (verplicht per 1 feb 2027), SAP onthulde 1.000 kant-en-klare agents, en Azure HorizonDB bereikte GA. De strijd verschoof zichtbaar van modelkwaliteit naar wie de agent-orchestratie en -governance controleert.

## 🔄 Wat verschoof er deze maand

**EU AI Act: van "nog tijd" naar "nu handhaving".** Begin november spraken de dagbriefings nog over "drie weken weg" en consultaties die sloten; half november werd de richtsnoer gepubliceerd in het Publicatieblad; eind november was de deadline een acuut, concreet actiepunt ("laatste werkdag vóór het weekend vóór de deadline"), en per 1-2 december zijn de verboden en de markeringsplicht daadwerkelijk van kracht. Dit is de duidelijkste maandbeweging: van beleidsvoorbereiding naar operationeel nalevingsrisico.

**Agent security: van incident naar erkend structureel risico.** Vroeg in de maand ging het nog over individuele kwetsbaarheden en CVE's (AgentCore, Copilot, LiteLLM). Medio november volgde een reeks bevestigde supply-chain-aanvallen (Fireworks AI-lek, getrojaniseerde PyPI-pakketten gericht op Azure/CI-CD-credentials). Tegen eind november bevestigden overheidsinstanties (Zwitserse NCSC) voor het eerst bewezen aanvallen waarbij AI-agents zelf het aanvalsmiddel waren, en liet een Chinese APT een autonome agent zelfstandig een zero-day ontdekken. De BlackFog-bevinding dat 56% van autonome agents buiten bestaande securitycontrols opereert, sluit de maand af met een kwantificering van het probleem. Agent security ging dus van "architecturaal onopgeloste bug" naar "actief geëxploiteerd risico met bevestigde statelijke actoren."

**Modelrace: van frontier-kwaliteit naar infrastructuur en prijs.** De eerste helft van november stond in het teken van een ongekende releasecascade: Claude Fable 5.2 & Mythos 5.2, Gemini 4 Carbon/Decision/Hydrogen/Neon, GPT-6 Cyber en GPT-6.2 Astra/Sol — soms meerdere majeure releases binnen dagen. Tegen eind november vertraagde het modelnieuws zichtbaar (DeepSeek's open-source wiskundemodel als uitzondering) en verschoof de aandacht naar wat labs en hyperscalers bóven de modellen bouwen: governance-lagen, agentregistries en goedkopere eigen modellen voor volumewerk. De vraag "welk model" maakte plaats voor "wie regelt de agent-architectuur."

**Anthropic: van beursgang-anticipatie naar marktleiderschap.** Begin november liep de IPO-roadshow nog op; medio november werd de prijs gezet en vond de notering plaats; eind november bevestigden onafhankelijke cijfers dat Anthropic OpenAI al voorbij is gestreefd in enterprise-marktaandeel. Binnen één maand verschoof Anthropic van "aanstaande beursgang" naar "bevestigde marktleider."

## 🔍 Domeinpatronen over de maand

### 🧠 Technologie & Modellen

November bracht een ongekende dichtheid aan frontier-releases: Claude Fable 5.2 & Mythos 5.2 (9 nov), Google Gemini 4 Carbon (10 nov), Decision (11 nov), Hydrogen (13-14 nov) en Neon (18-19 nov), OpenAI GPT-6 Cyber en GPT-6.2 Astra/Sol (17 nov), plus Alibaba Qwen4 Max, Tencent Hy4 Flash en Meta Muse Ember. Microsoft voegde op Ignite (17-21 nov) zeven eigen MAI-modellen toe, met MAI Code 2 als prijsdisruptor (5% van de kosten van Opus 5.5 voor 96% van de prestaties). Tegen het einde van de maand nam het tempo van modelnieuws af — DeepSeek's open-source IMO-gold wiskundemodel (29 nov, Apache 2.0) was de laatste noemenswaardige release — en verschoof de aandacht naar infrastructuur: Azure HorizonDB GA, SAP's 1.000 agents, Microsoft Agent 365. De rode draad: contextvensters groeien naar 1M tokens als standaard, prijzen dalen structureel, en Gartner's claim dat open modellen 90% van agentic werk kunnen overnemen voor een twintigste van de kosten verandert de adviesvraag van "welk frontier-model" naar "welk model past bij welke use case en welk budget."

### 🏛️ Governance & Beleid

De EU AI Act domineerde de maand volledig: Article 50-richtsnoeren gepubliceerd (12 nov), de eerste geharmoniseerde kwaliteitsmanagementstandaard EN 18286:2026 actief, en de deadline van 2 december die markering van generatieve content en verboden op NCII/CSAM verplicht stelde. De Annex III hoog-risico-verplichtingen zijn via de AI Omnibus uitgesteld naar december 2027 — een nuance die klanten vaak missen en die Ctac expliciet moet uitleggen. Nationaal presenteerde het Nederlandse kabinet op 6 november de AI-visie "Kiezen voor AI voor iedereen", met een aangekondigd Nederlands AI Safety Institute en een compute-plan voor begin 2027. Internationaal bewoog regelgeving sneller op deelstaatniveau dan federaal (New York's vijfjarig verbod op AI-chatbot-speelgoed voor kinderen) en sectoraal (Bank of England/FCA AI-cyberrichtlijnen voor de financiële sector).

### 🔐 Security & Risk

Dit domein liet de duidelijkste escalatie van de maand zien. Van losstaande kwetsbaarheden begin november (AgentCore account-takeover, Copilot RCE CVSS 9.6, EchoLeak zero-click exfiltratie, LiteLLM op de CISA KEV-lijst) via bevestigde supply-chain-aanvallen (Fireworks AI-lek dat een Claude Code-extensie bij 5.000 developers compromitteerde, getrojaniseerde Microsoft agent-framework-pakketten op PyPI) naar structureel erkende statelijke dreiging: Zwitserse NCSC bevestigde de eerste aanvallen met AI-agents als instrument en reageerde met een 24-uurs patchplicht; een Chinees-gelinkte actor liet een autonome agent (Cairn-framework) zelfstandig een zero-day vinden zonder menselijke sturing. De BlackFog-survey (56% van autonome agents buiten bestaande securitycontrols) en het gegeven dat exploitatietijd halveerde van 120 naar 80 dagen, bevestigen: de kloof tussen agentic adoptie en securityvolwassenheid is het structurele risico van de maand, niet een incident.

### 📈 Markt & Adoptie

Enterprise AI-uitgaven bereikten $177 miljard (5,4x groei, Menlo Ventures), terwijl 95% van bedrijven nog geen aantoonbaar rendement heeft gevonden — het "governance gap" blijft de komende maanden de centrale adoptievraag. Anthropic's beursgang en de overname van enterprise-marktleiderschap van OpenAI (43,8% vs. 40,6%) markeren een duidelijke machtsverschuiving. JP Morgan schatte dat 24 miljoen kenniswerkerbanen door AI worden geraakt — een transformationeel, niet alarmistisch signaal. Microsoft Copilot groeide 50% kwartaal-op-kwartaal in gebruik maar blijft steken op 4% penetratie van M365-licenties, wat aantoont dat gebruiksgroei en volledige adoptie twee verschillende grootheden zijn — een patroon dat ook in Nederland terugkomt (zie hieronder).

## 🇳🇱 Nederland & België

- **CBS: Nederlands AI-gebruik verdubbeld naar 41%** tegen eind november, maar de UvA/SEO-monitor concludeert dat bedrijven AI vooral inzetten voor bestaande processen — adoptie en echte transformatie zijn aantoonbaar twee verschillende dingen.
- **Benelux-middenmaandcijfers (Xebia):** Nederland 33%, België 34,5% adoptie van GenAI, maar slechts 24% toont meetbare bedrijfswaarde en 69% vreest Shadow AI — het waardegat is structureel, niet tijdelijk.
- **Kabinets-AI-visie "Kiezen voor AI voor iedereen"** (6 nov): aankondiging van een Nederlands AI Safety Institute en een compute-plan voor begin 2027; DNB benadrukt dat brede adoptie noodzakelijk is voor echte productiviteitswinst.
- **Berenschot/Nyenrode AI-Trendonderzoek:** beleidsmatig AI-gebruik in Nederlandse organisaties daalde van 27% naar 19% — adoptie stagneert op het niveau van formeel beleid, ook al stijgt het feitelijk gebruik.
- **WBSO-aanvraagdeadline voor AI-tokenkosten** nadert (vóór 1 januari 2027) — een concreet, kortetermijn actiepunt voor klantcommunicatie.

## 💼 Ctac-maandperspectief

- **Zet de compliance-propositie om van "voorbereiden" naar "aantonen en herstellen".** De 2 december-deadline is gepasseerd; bied klanten nu een snelle EU AI Act-audit (markering, NCII/CSAM-controle) als herstelactie, met een directe doorgroei naar Annex III-voorbereiding (deadline december 2027) als vervolgtraject.
- **Lanceer een AI Agent Security & Governance Scan als hoofdpropositie voor Q1 2027.** De dreiging is dit maand van theoretisch naar bevestigd gegaan (Zwitserse NCSC, Cairn-zero-day, 56% ongecontroleerde agents). Inventariseer bij klanten welke agents draaien, met welke rechten, buiten welke controls — dit is nu een boardroom-onderwerp, geen early-adopter-thema meer.
- **Positioneer Ctac als onafhankelijk, multi-model TCO-adviseur.** Met MAI Code 2, Muse Ember en Gartners 90%-voor-een-twintigste-claim is modelkeuze een scherpe kostenvraag geworden; bind geen klantadvies aan één vendor, juist nu prijsverschillen tussen labs structureel en groot zijn.
- **Begeleid klanten met Google Workspace-integraties nu naar de officiële MCP-servers**, vooruitlopend op het mandaat van 1 februari 2027 — migreren onder tijdsdruk in januari is vermijdbaar met tijdige actie in december.
- **Benut de WBSO-deadline (vóór 1 januari 2027)** als kort, tastbaar adviesmoment voor AI-tokenkosten bij klanten — laagdrempelige ingang met directe ROI, geschikt om in december actief te communiceren.

## 🎯 Vooruitblik komende maand

- Eerste handhavingssignalen na de EU AI Act-deadline van 2 december: verwacht reacties van de AI Office op de reeds verstuurde RFI's en mogelijk de eerste publieke acties.
- Voorbereiding op het Google MCP-mandaat voor Workspace (hard deadline 1 februari 2027) — klantmigraties moeten in december starten.
- WBSO-aanvraagdeadline voor AI-tokenkosten, vóór 1 januari 2027.
- Mogelijke verdere onthullingen over het Cairn-zero-day-incident en bredere reacties van westerse overheden op AI-gestuurde statelijke aanvallen.
- Dario Amodei bevestigde vertraging van het volgende Claude-model — mogelijk meer duidelijkheid over timing en reden in december.
- Jaarafsluitende cijfers en Q4-vooruitzichten van de grote AI-labs, inclusief eerste post-IPO kwartaalsignalen van Anthropic.

## 🗂️ Onderliggende weekoverzichten

- [ai-weekoverzicht-2026-W44.md](../weekoverzichten/ai-weekoverzicht-2026-W44.md) – gedeeltelijk (alleen zondag 1 november)
- [ai-weekoverzicht-2026-W45.md](../weekoverzichten/ai-weekoverzicht-2026-W45.md)
- [ai-weekoverzicht-2026-W46.md](../weekoverzichten/ai-weekoverzicht-2026-W46.md)
- [ai-weekoverzicht-2026-W47.md](../weekoverzichten/ai-weekoverzicht-2026-W47.md)
- [ai-weekoverzicht-2026-W48.md](../weekoverzichten/ai-weekoverzicht-2026-W48.md)
- [ai-weekoverzicht-2026-W49.md](../weekoverzichten/ai-weekoverzicht-2026-W49.md) – gedeeltelijk (alleen maandag 30 november)
