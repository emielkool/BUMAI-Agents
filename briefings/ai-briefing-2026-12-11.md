---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-11
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 11 december 2026

## 🔑 Highlights van de dag

- **Cryptografie-alarm:** Anthropic en OpenAI erkennen dat hun onderzoekers wiskundige zwaktes hebben gevonden in onderdelen van de internetencryptie. Geen directe dreiging, maar Cloudflare versnelt zijn post-quantum migratieplan naar 2027 — de race tegen kwantumcomputers is begonnen.
- **Amazon lanceert Ergo:** Het eerste open-weight model van Amazon (1,1 biljoen parameters) is uit. Ergo is geoptimaliseerd voor langlopende agenttaken op Amazon-chips en positioneert AWS nadrukkelijk als eigen AI-speler.
- **EU AI Act: nieuwe verboden actief:** Sinds 2 december 2026 vallen AI-systemen die niet-consensueel seksueel materiaal genereren (nudificatieapps) onder het verbod. Boetes tot €35 miljoen of 7% van de wereldwijde omzet. Dit is geen aankondiging meer — handhaving is live.
- **Dutch AI Regulatory Sandbox open:** De AP en RDI openen een sandbox waar ontwikkelaars vragen over de AI-verordening kunnen voorleggen. Aanmelden kan t/m 31 januari 2027 — concreet relevant voor Ctac-klanten die AI-producten bouwen.
- **Multi-model werkplek wint terrein:** Google's Gemini Agent for Workspace ondersteunt nu naast Gemini ook Claude Opus 5.5 en Sonnet 5.5, met OpenAI-modellen in preview. De enterprise-standaard is snel aan het verschuiven naar provider-agnostische orkestratielagen.

---

## 🧠 Technologie & Modellen

**Anthropic** bracht begin december twee nieuwe modellen uit: **Claude Fable 5.2** en **Claude Mythos 5.2** (4 december), gericht op technisch intensief werk, gevolgd door **Claude Haiku 5.5** (5 december) voor hoogvolume-toepassingen. De naamgeving suggereert een groeiende portfolio-differentiatie richting enterprise-specialisaties.

**Amazon Ergo** (1 december) is het eerste eigen open-weight model van Amazon met 1,1 biljoen parameters, geoptimaliseerd voor AWS-chips. Interessant is de positionering: Ergo is bedoeld om enterprise "data-uitlaat" te beschermen — een signaal dat Amazon ook op infrastructuurniveau de controle over AI-workloads wil houden.

**Google** lanceerde **Gemini Transcribe 1 en Transcribe Live 1** (10 december) voor batch- en real-time spraak-naar-tekst, met ondersteuning van opnames tot acht uur. Praktische toevoeging voor sectoren met hoge transcriptiebehoefte (zorg, juridisch, overheid).

**OpenAI** publiceerde resultaten van GPT-6.2 Astra voor cryo-elektronenmicroscopie (10 december): het model reconstrueert atoomstructuren uit microscoopbeelden zonder gespecialiseerde software, en evenart experts. Dit illustreert hoe frontier-modellen sneller specialistische domeinen binnendringen dan verwacht.

Op open-source front: **Qwen 4** van Alibaba en **Ash** (edge-AI voor fysieke apparaten) gelanceerd via Hugging Face (4 december). Open-source druk op frontier-modellen blijft onverminderd.

*Bronnen: [Anthropic nieuws](https://www.anthropic.com/news), [TechCrunch – Amazon Ergo](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/), [Google – Gemini Transcribe](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/), [OpenAI – molecuulstructuren](https://openai.com/index/reconstructing-molecular-structures-with-ai/)*

---

## 🏛️ Governance & Ethiek

**EU AI Act:** Sinds 2 december zijn de verboden op AI-gegenereerde niet-consensuele seksuele beelden en CSAM van kracht. Tegelijk sloot de overgangsperiode voor Article 50(2) (transparantieplichten voor bestaande systemen) — wie nog niet compliant is, riskeert nu handhaving. De Commissie houdt een publieke consultatie open tot 8 januari 2027 over de bijbehorende richtlijnen.

**Nederland:** De **Autoriteit Persoonsgegevens** waarschuwt in haar zevende AI- en algoritmerapport (RAN7) dat AI de maatschappelijke ongelijkheid kan vergroten en roept het kabinet op tot een nationaal kennisprogramma. Tegelijk presenteerde het **kabinet** op 7 december een regieplan voor AI in het funderend onderwijs — scholen moeten in 2030 aan digitale veiligheidsnormen voldoen.

**Rechtszaken:** Het Nederlandse bedrijf **Icecat** eist €155 miljoen van OpenAI wegens vermeend ongelicenseerd gebruik van productdata (NOS). Auteursrechtenorganisatie **Stichting Lira** dagvaardde Meta wegens training op auteursrechtelijk beschermd Nederlands materiaal. Beide zaken markeren een escalatie in de Europese rechtspositie rondom trainingdata.

*Bronnen: [EU AI Act tracker](https://artificialintelligenceact.eu/implementation-timeline/), [EC – verbod nudificatieapps](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply), [Computable – AP waarschuwing](https://www.computable.nl/2026/12/07/ai-dreigt-ongelijkheid-fors-te-vergroten-waarschuwt-ap/), [NOS – Icecat vs OpenAI](https://nos.nl/artikel/2641948-voor-het-eerst-sleept-nederlands-bedrijf-openai-voor-rechter-eist-155-miljoen)*

---

## 🔐 Security & Risk

De week stond in het teken van het **cryptografie-debat**: Anthropic- en OpenAI-onderzoekers publiceerden dat ze wiskundige zwaktes hebben gevonden in onderdelen van het fundament van internetencryptie. Beide labs benadrukken dat er geen directe publieke dreiging is en dat ze geen werkende aanval hebben gedemonstreerd. Toch: Anthropic heeft Claude per 8 december verboden om te worden ingezet voor onderzoek naar dit soort kwetsbaarheden — ook voor gebruikers in het Cyber Verification Program. Cloudflare versnelt zijn post-quantum migratie naar 2027. Dit is geen acute crisis, maar het tempo van de transitie naar post-kwantumcryptografie moet omhoog.

**DoorDash-datalek:** 273 miljoen gebruikersgegevens gelekt; aanvallers maakten gebruik van AI-tools voor toegang. Dit bevestigt de trend: AI verlaagt de drempel voor aanvallen op schaal.

**Prompt injection:** Gray Swan's evaluatie (1 december) laat zien dat Nvidia's Nemotron 3.5 Super VL bij 94,3% van de aanvallen kwetsbaar is. Claude-modellen scoren beduidend beter. Voor enterprise-AI-deployments blijft prompt injection een onderschat operationeel risico.

*Bronnen: [TechCrunch – cryptografie-crisis](https://techcrunch.com/2026/12/08/making-sense-of-silicon-valleys-fears-of-broken-web-encryption/), [TechCrunch – Anthropic verbod Claude op encryptie](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/), [VentureBeat – cryptografie-crisis uitgelegd](https://venturebeat.com/security/the-great-cryptography-crisis-of-2026-whats-happening-and-what-should-you-do-about-it), [TechCrunch – DoorDash lek](https://techcrunch.com/2026/12/07/doordash-data-breach-leaks-over-273m-users-addresses/)*

---

## 📈 Markt & Adoptie

**Google** lanceerde de **Gemini Agent for Workspace** (9 december) als een persistent cloudplatform — geen browsersidebar meer maar een volledige runtimelaag. Opvallend: administrators kunnen nu Claude Opus 5.5 en Sonnet 5.5 inschakelen, met OpenAI-modellen in preview. Google claimt dat bijna 90% van de Fortune 100 Gemini gebruikt.

**Microsoft** bevestigt een soortgelijke multi-model aanpak in Copilot: Anthropic Opus/Sonnet, OpenAI GPT-5.6 Sol en eigen MAI-modellen — alles onder Entra ID-governance. Microsoft's AI-directeur bevestigde dat het bedrijf pas "vrij" is om superintelligentie na te streven nu het OpenAI-partnerschap zes maanden geleden afliep.

**Structurele adoptiezorg:** Twee derde van de bedrijven zit nog in de pilot-fase van generatieve AI (Gartner). De belofte van enterprise-AI is helder; de executie stagneert — een patroon dat in NL/BE zeker herkenbaar is.

**Marktdynamiek:** Concept haalde $18 miljoen op voor een platform dat AI-agents leert samenwerken als collega's (8 december). Compute blijft een rem: TechCrunch stelt dat de grootste belemmering voor autonome AI de rekenkracht is, niet het modelontwerp.

*Bronnen: [VentureBeat – Gemini Agent for Workspace](https://venturebeat.com/orchestration/google-launches-its-gemini-agent-for-workspace-with-support-for-anthropic-openai-and-new-minis-for-individual-employees), [CIO Dive – Microsoft vs Google markt](https://www.ciodive.com/news/microsoft-google-rule-ai-market-enterprises/808311/), [TechCrunch – Concept $18M](https://techcrunch.com/2026/12/08/concept-raises-18m-to-teach-ai-agents-how-to-be-good-coworkers/), [VentureBeat – Microsoft AI chief](https://venturebeat.com/ai/microsoft-ai-chief-says-company-was-set-free-from-openai-to-pursue-superintelligence)*

---

## 💡 Ctac-relevantie

**Dutch AI Regulatory Sandbox** is direct bruikbaar: klanten van Ctac die AI-systemen bouwen of hebben lopen, kunnen nu begeleiding vragen bij de AP en RDI over AI Act-compliance. Dit is een concreet gesprekspunt richting klanten in reguleerde sectoren (zorg, overheid, finance) — Ctac kan hier als gids optreden voor de sandbox-aanmelding vóór 31 januari.

**Multi-model orkestratielaag** wordt de nieuwe enterprise-realiteit. Zowel Microsoft als Google bieden nu provider-agnostische lagen aan, waarbinnen Claude, GPT en eigen modellen door elkaar draaien. Ctac's AI-propositie moet hier rekening mee houden: klanten kiezen straks niet meer één model, maar één platform. De vraag is in welke platform-ecosystemen Ctac expertise opbouwt.

**Cryptografie-vraagstuk:** Organisaties die afhankelijk zijn van klassieke encryptie (en dat zijn vrijwel alle Ctac-klanten) moeten de post-quantum-roadmap serieus nemen. Dit is geen ver-van-mijn-bed-show meer: Cloudflare migreert al in 2027. Voor Ctac-klanten in finance en overheid is dit een adviesgesprek waard.

**Auteursrechtrisico:** De Icecat- en Lira-zaken gaan over trainingsdata, maar de bredere vraag — welke content mogen klanten inzetten voor fine-tuning of RAG? — blijft onbeantwoord. Ctac doet er goed aan dit als aandachtspunt op te nemen in AI-implementatietrajecten.

---

## 📚 Bronnen & verder lezen

- [Anthropic nieuws](https://www.anthropic.com/news)
- [TechCrunch – Amazon Ergo open-weight model](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
- [Google – Gemini Transcribe 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)
- [OpenAI – molecuulstructuren met AI](https://openai.com/index/reconstructing-molecular-structures-with-ai/)
- [EU AI Act – implementatietijdlijn](https://artificialintelligenceact.eu/implementation-timeline/)
- [EC – verbod AI-nudificatieapps](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply)
- [TechCrunch – cryptografie-crisis uitgelegd](https://techcrunch.com/2026/12/08/making-sense-of-silicon-valleys-fears-of-broken-web-encryption/)
- [TechCrunch – Anthropic verbiedt Claude voor encryptieonderzoek](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/)
- [VentureBeat – The Great Cryptography Crisis of 2026](https://venturebeat.com/security/the-great-cryptography-crisis-of-2026-whats-happening-and-what-should-you-do-about-it)
- [VentureBeat – Gemini Agent for Workspace](https://venturebeat.com/orchestration/google-launches-its-gemini-agent-for-workspace-with-support-for-anthropic-openai-and-new-minis-for-individual-enterprises)
- [CIO Dive – Microsoft en Google domineren enterprise AI-markt](https://www.ciodive.com/news/microsoft-google-rule-ai-market-enterprises/808311/)
- [Computable – AP waarschuwt voor AI-ongelijkheid](https://www.computable.nl/2026/12/07/ai-dreigt-ongelijkheid-fors-te-vergroten-waarschuwt-ap/)
- [Computable – Dutch AI Regulatory Sandbox geopend](https://www.computable.nl/2026/12/10/kort-34-miljoen-voor-deftechbedrijf-livedrop-dutch-ai-regulatory-sandbox-geopend-en-meer/)
- [NOS – Icecat sleept OpenAI voor rechter](https://nos.nl/artikel/2641948-voor-het-eerst-sleept-nederlands-bedrijf-openai-voor-rechter-eist-155-miljoen)
- [TechCrunch – DoorDash datalek 273M gebruikers](https://techcrunch.com/2026/12/07/doordash-data-breach-leaks-over-273m-users-addresses/)
