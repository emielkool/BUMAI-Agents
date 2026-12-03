---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-01
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 1 december 2026

## 🔑 Highlights van de dag

- **EU AI Act: twee nieuwe verboden per vandaag** – Per 2 december 2026 zijn generatieve AI-systemen verplicht machine-leesbare markeringen op hun output te zetten. Tegelijk gaan twee nieuwe verboden in: AI die niet-consensuele intieme afbeeldingen genereert ('nudifiers') en AI die kindermisbruikmateriaal produceert, zijn verboden.
- **OpenAI en Anthropic: rem op AI-ontwikkeling** – De CEO's van beide labs pleitten gisteren publiekelijk voor bevoegdheid van de Amerikaanse overheid om geavanceerde AI-ontwikkeling tijdelijk stil te leggen. Anthropic vertraagt bovendien de release van zijn volgende model, met veiligheidsoverwegingen als reden.
- **AI-aanval op de Canadese overheid** – Ottawa meldde een succesvolle AI-ondersteunde cyberaanval op overheidssystemen. Dit is de tweede AI-geassisteerde aanval op een westerse overheid in korte tijd, na een incident bij de Europese Commissie.
- **OpenAI gooit modelportfolio volledig om** – Op 11 december worden GPT-5, GPT-5 mini en o3 buiten gebruik gesteld. Opvolgers zijn GPT-6.1-sol, GPT-6.1-terra en GPT-6.1-luna. Prijzen voor Gemini 4 Carbon en Argon verdubbelen per vandaag.
- **Nederlandse AI-adoptie meer dan verdubbeld** – CBS meldt dat 41% van de Nederlandse bedrijven (10+ werknemers) in 2026 AI gebruikt, meer dan het dubbele van 2025. België staat vierde in de EU met 34,5%.

---

## 🧠 Technologie & Modellen

**OpenAI versnelt generatiewisseling.** Op 11 december vervallen GPT-5, GPT-5 mini, GPT-5 nano, GPT-5 pro, o3 en o3-pro. Vervangers zijn GPT-6.1-sol, GPT-6.1-terra en GPT-6.1-luna. Tegelijk sluit OpenAI op 15 december de mogelijkheid om nieuwe fine-tuned modellen aan te maken op de oudere generaties. Voor organisaties die nog op GPT-5-modellen draaien is dit een harde migratiedeadline.

**November-releases: GPT-6.2 en Gemini 4 Neon.** Volgens meerdere aggregators bracht OpenAI op 17 november GPT-6.2 Astra en Sol uit, en Google op 18 november Gemini 4 Neon — na eerder Carbon (10 nov) en Hydrogen (12 nov). Anthropic zou op 9 november Fable 5.2 hebben uitgebracht, maar officiële bevestiging ontbreekt. De modellenkalender is druk; niet alle namen zijn via officiële bronnen geverifieerd.

**Mistral lanceert open multimodaal model.** Mistral's Multimodal Embed (Clipstral) is een 1,2 miljard parameter open-weight model voor beeld, video en meertalige tekst. Kleine, open modellen voor multimodale embedding zijn relevant voor on-premise of edge-deployments.

**Anthropic vertraagt volgende release.** CEO Dario Amodei bevestigde de vertraging en koppelde die aan veiligheidsoverwegingen. Geen nieuwe datum gegeven.

*Bronnen: [The Neuron AI digest](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-1-2026/), [CloudQuell model tracker](https://www.cloudquell.com/blog/new-ai-models/), [tecadmin.net November 2026](https://tecadmin.net/november-2026-ai-model-releases/)*

---

## 🏛️ Governance & Ethiek

**EU AI Act: deadlines worden werkelijkheid.** Per 2 december 2026 treden twee wijzigingen in werking uit de Digital Omnibus (Verordening EU 2026/1744):

1. AI-systemen die vóór 2 augustus 2026 al op de EU-markt waren, moeten nu machine-leesbare markeringen op AI-gegenereerde content plaatsen (artikel 50).
2. Nieuwe verboden in artikel 5: AI die niet-consensuele intieme beelden genereert en AI die CSAM produceert zijn per vandaag verboden.

De zwaardere verplichtingen voor hoog-risico systemen (Annex III) zijn via de Omnibus uitgesteld naar december 2027.

**Amodei en Altman vragen rem op frontier-AI.** Bloomberg meldde gisteren dat beide CEO's de Amerikaanse overheid willen uitrusten met bevoegdheden om geavanceerde AI-ontwikkeling tijdelijk te stoppen. Dit is een opmerkelijke positie voor bedrijven die tegelijk sneller dan ooit ontwikkelen — te lezen als een combinatie van oprechte bezorgdheid en strategische positionering tegenover regulering.

*Bronnen: [CASRAI – EU AI Act 2 december](https://casrai.org/news/eu-ai-act-2-december-2026-obligations-article-50), [elan1.ai](https://www.elan1.ai/insights/regulation-watch/eu-ai-act-2-december-2026), [Bloomberg](https://bloomberg.com/news/articles/2026-11-30/anthropic-delays-new-model-urges-rules-to-slow-ai-development)*

---

## 🔐 Security & Risk

**Canada getroffen door AI-ondersteunde cyberaanval.** Het Canadese Office of the Chief Information Officer meldde ongeautoriseerde netwerktoegang waarbij aanvallers AI-tools inzetten. Sommige publiek toegankelijke diensten gaan tijdelijk offline. Dit volgt op een eerder incident bij de Europese Commissie — het patroon van AI-geassisteerde staatsaanvallen zet zich versneld voort.

**Rhysida ransomware-affiliate gebruikt AI-codeeragent.** Een Rhysida-groep zette OpenCode (open-source AI-codeeragent) in voor aanvallen op organisaties in meerdere landen. Dit is een vroeg maar concreet voorbeeld van AI-tools in de offensieve killchain.

**Weight2Shell: nieuwe backdoor-techniek.** Beveiligingsonderzoekers van CertiK demonstreerden een techniek die gebruik maakt van rekenverschillen tussen hardwareplatformen om een backdoor in AI-modelgewichten te verstoppen. Nog experimenteel, maar relevant voor organisaties die modellen downloaden en deployen.

**Infostealers richten zich op AI-tokens.** Gestolen API-tokens en sessiecookies van AI-ontwikkeltools behouden toegang na een wachtwoordreset of MFA-prompt. Dit maakt AI-credentials een aantrekkelijk doelwit naast traditionele credentials.

*Bronnen: [CBC – Canadese overheidsaanval](https://www.cbc.ca/lite/story/9.7442795), [urgent.news](https://urgent.news/2026/12/01/canadian-government-says-it-was-targeted-by-ai-enabled-cyberattack), [lavx.hu security recap](https://news.lavx.hu/article/weekly-cybersecurity-recap-drupal-flaw-1password-breach-ai-linked-attacks-and-an-encryption-ruling)*

---

## 📈 Markt & Adoptie

**Enterprise AI-uitgaven: $177 miljard.** Menlo Ventures schat de wereldwijde enterprise AI-uitgaven per september 2026 op $176,8 miljard. Anthropic, OpenAI en Google beheersen 69% van die markt. De groeicurve is nog steil.

**Microsoft bouwt eigen frontier-model.** Mustafa Suleyman (Microsoft AI) meldde dat Microsoft significante vooruitgang boekt met een eigen general-purpose frontier-model, naast zes gespecialiseerde modellen gepresenteerd tijdens Ignite. Dit signaleert dat Microsoft zijn afhankelijkheid van OpenAI wil verminderen — een verschuiving die de hele Microsoft-partnerstack (inclusief Azure AI) raakt.

**Amazon betreedt kantoorautomatisering.** AWS lanceert Quick Docs (preview december), Quick Sheets en Quick Slides (januari). Directe concurrent voor Microsoft 365 Copilot en Google Workspace. Amazon is derde marktpartij in de AI-kantoormarkt.

**Nederland: 41% bedrijfs-AI-adoptie in 2026.** CBS meldt een verdubbeling ten opzichte van 2025, met de sterkste groei bij het MKB. België staat vierde in de EU-ranglijst (34,5% Eurostat 2025). Beide landen lopen voor op het EU-gemiddelde van circa 20%.

*Bronnen: [GeekWire – Amazon](https://geekwire.com/2026/amazon-takes-on-microsoft-365-and-google-docs-with-its-own-ai-native-docs-spreadsheets-and-slides), [CryptoBriefing – enterprise spending](https://cryptobriefing.com/enterprise-ai-spending-to-hit-177b-in-2026-led-by-anthropic-openai-google/), [IndexBox – CBS cijfers](https://www.indexbox.io/blog/ai-adoption-by-enterprises-more-than-doubles-in-2026-cbs-reports/), [ITdaily – België](https://itdaily.com/news/software/belgium-european-leaders-ai-adoption/)*

---

## 💡 Ctac-relevantie

**EU AI Act deadlines zijn nu.** De verplichte AI-contentmarkeringen en de nieuwe verboden per 2 december zijn direct relevant voor klanten die generatieve AI inzetten. Ctac kan waarde bieden door klanten te helpen hun AI-toepassingen te toetsen op EU AI Act-compliance — met name de Annex III high-risk beoordeling die in december 2027 volgt is een conversatieopener voor strategisch advies nu.

**Microsoft's eigengemaakte modellen veranderen de Azure-propositie.** Als Microsoft zijn afhankelijkheid van OpenAI vermindert, verschuift de Azure AI-propositie. Klanten die nu Azure OpenAI-diensten afnemen moeten op termijn rekening houden met een transitie. Ctac kan dit als adviesmoment benutten.

**CBS-cijfer 41% biedt commerciële opening.** De snelle adoptiegroei bij NL-MKB (van circa 20% naar 41% in één jaar) betekent dat veel nieuwe gebruikers onervaren zijn met verantwoord AI-gebruik, compliance en security. Dat is precies het segment waar Ctac als implementatiepartner en adviseur waarde toevoegt.

**AI-security wordt boardroom-thema.** De Canadese overheidsaanval en het Rhysida-incident maken AI-security concreet voor CISOs en bestuurders. Ctac's AI-unit kan positioneren op veilig AI-gebruik — niet als hype maar als actueel risicobeheer.

---

## 📚 Bronnen & verder lezen

- [The Neuron AI – 1 december 2026](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-1-2026/)
- [CloudQuell – New AI Models 2026](https://www.cloudquell.com/blog/new-ai-models/)
- [CASRAI – EU AI Act 2 december 2026](https://casrai.org/news/eu-ai-act-2-december-2026-obligations-article-50)
- [elan1.ai – EU AI Act 2 december: wat verandert](https://www.elan1.ai/insights/regulation-watch/eu-ai-act-2-december-2026)
- [EU AI Act implementatietijdlijn](https://www.euaiact.com/implementation-timeline)
- [Bloomberg – Anthropic vertraagt model, pleit voor rem](https://bloomberg.com/news/articles/2026-11-30/anthropic-delays-new-model-urges-rules-to-slow-ai-development)
- [Al Jazeera – Anthropic vertraging](https://aljazeera.com/economy/2026/11/30/anthropic-delays-ai-model-release-to-focus-on-safer-technology)
- [CBC – Canadese overheidsaanval](https://www.cbc.ca/lite/story/9.7442795)
- [GeekWire – Amazon vs Microsoft 365](https://geekwire.com/2026/amazon-takes-on-microsoft-365-and-google-docs-with-its-own-ai-native-docs-spreadsheets-and-slides)
- [CryptoBriefing – Enterprise AI spending $177B](https://cryptobriefing.com/enterprise-ai-spending-to-hit-177b-in-2026-led-by-anthropic-openai-google/)
- [IndexBox – CBS AI-adoptie Nederland 2026](https://www.indexbox.io/blog/ai-adoption-by-enterprises-more-than-doubles-in-2026-cbs-reports/)
- [ITdaily – België Europese leider AI-adoptie](https://itdaily.com/news/software/belgium-european-leaders-ai-adoption/)
- [tecadmin.net – November 2026 AI releases](https://tecadmin.net/november-2026-ai-model-releases/)
