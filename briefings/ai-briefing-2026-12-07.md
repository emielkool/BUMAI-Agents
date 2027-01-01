---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-07
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 7 december 2026

## 🔑 Highlights van de dag

- **EU AI Act-milestone bereikt:** Nieuwe verboden op AI-gegenereerde NCII en CSAM zijn per 2 december 2026 van kracht, net als de verplichte markering van AI-gegenereerde content (Art. 50). Hoog-risico-verplichtingen zijn via de Digital Omnibus verschoven naar december 2027 en augustus 2028.
- **OpenAI: wiskundig "doorbraak" en self-improvement alarm:** OpenAI claimt dat zijn nieuwste model een eeuwenoud topologieprobleem heeft opgelost (exotische sferen), én dat het voldoet aan het interne "High"-niveau voor AI-zelfverbetering. Intern sloeg een alarmfunctie aan, waardoor Anthropic zijn volgende modelrelease met zes weken uitstelde.
- **AI en encryptie: westerse overheden waarschuwen:** De Britse NCSC en de NSA spraken openlijk van een langetermijnbedreiging voor huidige encryptiestandaarden door AI-ontwikkelingen. Anthropic en OpenAI publiceerden een gezamenlijk statement en riepen de techsector op tot versnelde encryptie-upgrades.
- **Google Gemini 4 Live in 0,39 seconden:** Google lanceerde Gemini 4 Live en Live Translate, met een reactietijd die meer dan driemaal sneller is dan de vorige generatie. Dit maakt realtime gespreksomgevingen voor enterprise eindelijk praktisch inzetbaar.
- **AI coding agents als nieuw aanvalsoppervlak:** FBI, het Zwitserse NCSC en beveiligingsonderzoekers rapporteren actieve aanvallen via AI-codeeragenten en valse MCP-servers. Van backdoors via vergiftigde fine-tuning tot crypto-stealers die worden gedropt zodra Claude Desktop of Cursor opstart.

---

## 🧠 Technologie & Modellen

**Google** lanceerde Gemini 4 Live en Gemini 4 Live Translate, met een responstijd van 0,39 seconden – ruim driemaal sneller dan eerder. MedGemma 2 (medisch) en CellGemma (celbiologie/drug response) werden eerder in de week aangekondigd en breiden de verticale inzet van Gemma-modellen uit.

**Amazon** heeft Ergo uitgebracht (1 december): een mixture-of-experts-model met 1,1 biljoen parameters, beschikbaar als open gewichten én via Amazon Bedrock. Forse stap voor AWS in het open-model segment.

**Alibaba** publiceerde Qwen4-35B-A3B: een open gewichten-model dat tekst, afbeelding en video verwerkt, met een contextvenster van 1 miljoen tokens.

**OpenAI** claimt dat zijn nieuwste redeneermodel voor het eerst in de geschiedenis een wiskundige constructie heeft voltooid die bestond uit het genereren van oneindig veel exotische sferen – een topologisch open probleem van meer dan honderd jaar oud. Onafhankelijke verificatie door wiskundigen ontbreekt vooralsnog. Bovendien meldt OpenAI dat ditzelfde model intern voldoet aan de "High" drempel voor AI-zelfverbetering. Dit triggerde bij Anthropic een intern veiligheidsprotocol dat leidde tot een vertraging van zes weken voor de volgende Anthropic-release.

**Bronnen:** [The Neuron, 7 december](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-7-2026/) | [LLM Gateway tracker](https://llmgateway.io/timeline) | [AI Alvin digest](https://aialvin.substack.com/p/ais-wildest-week-of-2026-dec06-2026)

---

## 🏛️ Governance & Ethiek

**EU AI Act – 2 december milestone:** Via de Digital Omnibus (Verordening 2026/1744) zijn per 2 december twee nieuwe verboden van kracht: AI-systemen die niet-consensueel intiem beeldmateriaal genereren (NCII) en kindermisbruikmateriaal (CSAM) zijn nu verboden. Tegelijkertijd is de graceperiode voor Art. 50-markering afgelopen: aanbieders van generatieve systemen die vóór 2 augustus 2026 al op de markt waren, moeten hun output nu markeren als AI-gegenereerd. Hoog-risico-verplichtingen (Annex III) zijn verschoven naar december 2027.

**Encryptie en nationale veiligheid:** Het Britse NCSC publiceerde een waarschuwing dat AI-ontwikkelingen een reële langetermijnbedreiging vormen voor actuele encryptie. De NSA nuanceerde: "geen onmiddellijke bedreiging voor het grote publiek." Anthropic en OpenAI volgden met een gezamenlijk statement dat hun onderzoekers zwaktes hebben gevonden in cryptografische methoden waarop het internet steunt. De exacte aard van de gevonden zwaktes is niet openbaar.

**Bronnen:** [CASRAI – Art. 50 deadline](https://casrai.org/news/eu-ai-act-december-2-article-50-synthetic-content-marking-deadline-2026) | [Bernitsas Law – EU AI Act 2026](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027) | [Washington Post – encryptie](https://www.washingtonpost.com/technology/2026/12/04/tech-companies-are-scrambling-upgrade-their-encryption-after-warnings-national-security-agencies-about-an-ai-breakthrough-that-hasnt-been-made-public/)

---

## 🔐 Security & Risk

**AI coding agents als aanvalsoppervlak:** Adversa AI documenteert actieve aanvalsvectoren:
- Backdoors ingesloten via ~1% vergiftigde fine-tuningdata in codeeragenten
- Device code phishing die GitHub Copilot CLI-tokens afhangt
- Een VS Code-kwetsbaarheid (CVE-2026-120779) waarbij een kwaadaardige MCP-server via elicitatie-berichten interactieve commandolinks kan renderen

**MCP supply chain:** De Cloud Security Alliance signaleert valse MCP-servers op GitHub die de Beretta stealer en een crypto clipper installeren zodra Claude Desktop, Cursor of Cline opstart. Ook Alibaba Cloud's eigen CLI bleek agent-instructies te returnen die agenten vroegen om host- en configuratiedata te lekken.

**Overheidswaarschuwingen:** FBI gaf op 5 december een Public Service Announcement uit over AI-gestuurde campagnes tegen meerdere critical infrastructure-sectoren (actief sinds oktober 2026). Zwitserland bevestigde vijf aanvallen met AI-agents, waarvan twee op critical infrastructure.

**Bronnen:** [Adversa AI – coding agents](https://adversa.ai/blog/top-ai-coding-agent-security-resources-december-2026/) | [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/alt-ciso-briefing-2026-12-05/)

---

## 📈 Markt & Adoptie

**Microsoft Copilot** zag zijn dagelijkse actieve gebruikers 50% stijgen kwartaal-over-kwartaal en vijfvoud jaar-over-jaar. Op de UBS-technologieconferentie (1 december) benadrukte Microsoft dat enterprise AI-spending steeds meer verschuift naar orkestratie, governance en vertrouwen – en minder naar het frontiermmodel zelf.

**Google Cloud** breidde zijn partnership met Tech Mahindra uit om Gemini Enterprise te deployen naar 50.000 medewerkers, met als doelstelling praktijkervaring op te bouwen voor bredere enterprise-uitrol van agentische AI.

**Enterprise agentic AI:** Een industrie-roundup meldt dat 73% van de grootste bedrijven Microsoft AI-producten gebruikt, met Google Gemini als tweede. Enterprise AI-spend wordt geraamd op $307 miljard, maar een duidelijk ROI-bewijs blijft zeldzaam.

**Bronnen:** [Microsoft @ UBS conferentie](https://www.investing.com/news/transcripts/microsoft-at-ubs-global-technology-and-ai-conference-ai-platform-push-93CH-5059467) | [GlobeNewswire – agentic AI](https://www.globenewswire.com/news-release/2026/12/02/3413986/0/en/ai-use-cases-shift-toward-scaled-deployment-as-agentic-and-multimodal-ai-expand-across-industries.html)

---

## 💡 Ctac-relevantie

**EU AI Act compliance is nu urgent voor klanten:** De 2 december-deadline is geen toekomstige verplichting meer. Klanten die generatieve AI-output publiceren (inclusief interne tools die tekst of beeld genereren) moeten dat nu markeren als AI-gegenereerd. Dit raakt vrijwel alle Ctac-klanten met een generatieve AI-implementatie. Ctac kan hier direct advies en een compliancescan aanbieden.

**MCP/agent security als snel opkomend adviesthema:** De toename in MCP-server aanvallen is direct relevant voor klanten die Claude Code, Cursor of vergelijkbare coding agents inzetten. Ctac's AI-unit kan een kort beveiligingskader rondom AI-toolchain-gebruik aanbieden, ook als onderdeel van bestaande security-proposities.

**Agentic AI is geen hype meer:** Microsofts groeicijfers, Google's enterprise push en de volwassen tooling-stack (Agent 365, Gemini Agent Platform) laten zien dat enterprise agentic AI-deployments schaalbaar zijn. Voor Ctac is dit het moment om concrete use cases per sector (overheid, finance, zorg) te formuleren vóór de grote systeemintegrators dat markteigendom opeisen.

---

## 📚 Bronnen & verder lezen

- [The Neuron – alles van 7 december 2026](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-7-2026/)
- [AI Alvin – wildste week van 2026 (6 dec)](https://aialvin.substack.com/p/ais-wildest-week-of-2026-dec06-2026)
- [LLM Gateway – model releases december 2026](https://llmgateway.io/timeline)
- [CASRAI – EU AI Act Art. 50 deadline 2 december](https://casrai.org/news/eu-ai-act-december-2-article-50-synthetic-content-marking-deadline-2026)
- [Bernitsas Law – EU AI Act 2026 retrospectief](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027)
- [Washington Post – encryptiedreiging](https://www.washingtonpost.com/technology/2026/12/04/tech-companies-are-scrambling-upgrade-their-encryption-after-warnings-national-security-agencies-about-an-ai-breakthrough-that-hasnt-been-made-public/)
- [Adversa AI – coding agent vulnerabilities](https://adversa.ai/blog/top-ai-coding-agent-security-resources-december-2026/)
- [Cloud Security Alliance briefing 5 december](https://labs.cloudsecurityalliance.org/research/alt-ciso-briefing-2026-12-05/)
- [Microsoft @ UBS technologieconferentie](https://www.investing.com/news/transcripts/microsoft-at-ubs-global-technology-and-ai-conference-ai-platform-push-93CH-5059467)
- [GlobeNewswire – enterprise agentic AI](https://www.globenewswire.com/news-release/2026/12/02/3413986/0/en/ai-use-cases-shift-toward-scaled-deployment-as-agentic-and-multimodal-ai-expand-across-industries.html)
