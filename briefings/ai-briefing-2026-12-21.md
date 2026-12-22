---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-21
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 21 december 2026

## 🔑 Highlights van de dag

- **GPT-6.3 Astra + GPT-Live-1.2 zijn live**: OpenAI rolt twee significante updates uit — een verbeterd reasoning-model en een full-duplex videomodel dat standaard wordt voor betaalde ChatGPT-gebruikers. Dit markeert een versnelling van multimodale agents in productie.
- **AI-Hulud-worm richt zich op AI-agentconfiguraties**: Een zichzelf replicerende worm heeft 385 repositories bereikt door de initiatiebestanden van AI-agents te manipuleren — een nieuw aanvalspatroon dat governance rond agentische AI-deployments urgent maakt.
- **EU AI Act: transpositiegrens 2 december al gepasseerd**: Vanaf 2 december 2026 gelden nieuwe verboden op AI-gegenereerde intieme beelden zonder toestemming (en CSAM). Transparantieverplichtingen voor AI-gegenereerde content zijn nu afdwingbaar voor systemen op de markt gebracht na augustus 2026.
- **Anthropic breikt marktwaardering van $2 biljoen**: Mede gevoed door veranderingen in het enterprise-landschap; tegelijkertijd beperkt Anthropic het gebruik van Claude voor het pretrainen van nieuwe AI-modellen.
- **DeepSeek V4.1-Flash-1214 beschikbaar als open-source**: MIT-licentie, autonome desktopbediening, Terminal-Bench score omhoog van 39,2% naar 61,1% — open-source agentic AI loopt snel in op frontier-modellen.

---

## 🧠 Technologie & Modellen

**OpenAI** bracht op 11 december **GPT-6.3 Astra** uit, met verbeteringen voor coderen, visueel ontwerp en analyse. Op 18 december volgde **GPT-Live-1.2**, een full-duplex model dat video begrijpt en standaard wordt voor betaalde tiers — ook via de API beschikbaar. GPT-5.6 Sol wordt op 23 december uit ChatGPT verwijderd.

**DeepSeek** publiceerde op 14 december **V4.1-Flash-1214** onder MIT-licentie, met parallel tool calling en autonome desktopbesturing. De sprong in Terminal-Bench (van 39,2% naar 61,1%) is groot, al komen de benchmarkscores van DeepSeek zelf.

**Meta** lanceerde **Muse Glimmer 1.5** (18 december), gericht op offline coding agents op laptops van 32 GB — met het kanttekening dat de demo op 64 GB draaide.

**Mistral** bracht twee nieuwe open-weight modellen uit op 17 december, expliciet gericht op competitie met Chinese open-source dominantie.

**Anthropic** voegde op 17 december stembediening toe aan Claude met taakuitvoering in 60 talen. Opmerkelijker is het interne **Model 7**, dat niet publiek beschikbaar komt en kan redeneren zonder leesbare chain-of-thought — een monitoringzorg.

**Google** lanceerde **Gemini Helium**, een goedkoper model voor agentische toepassingen, en kondigde **Gemini Titanium** aan als cybersecurity-model dat >100 kritieke kwetsbaarheden in 48 uur claimt te vinden.

*Bronnen: [TechCrunch – Claude stembediening](https://techcrunch.com/2026/12/17/claude-will-now-let-you-trigger-tasks-and-write-emails-by-voice/), [TechCrunch – ChatGPT Live Video](https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/), [VentureBeat – DeepSeek V4.1](https://venturebeat.com/technology/deepseek-v4-1-flash-1214-arrives-as-open-weights-under-mit-license-with-autonomous-desktop-control), [VentureBeat – Meta Muse Glimmer](https://venturebeat.com/technology/metas-muse-glimmer-1-5-brings-offline-ai-coding-agents-to-a-32gb-macbook-pro-and-high-end-windows-pcs)*

---

## 🏛️ Governance & Ethiek

**EU AI Act** heeft op 2 december 2026 een nieuwe batch verplichtingen van kracht laten gaan. Via de **Digital Omnibus on AI** (Verordening 2026/1744, gepubliceerd 24 juli 2026) zijn twee nieuwe verboden ingevoerd in Artikel 5(1): het genereren van niet-consensuele intieme beelden en CSAM. Boetes: tot €35 miljoen of 7% van de wereldwijde jaaromzet.

Transparantieverplichting van **Artikel 50(2)** — het markeren en detecteerbaar maken van AI-gegenereerde content — geldt nu voor alle systemen op de markt na 2 augustus 2026. Hoog-risico AI-regels (Bijlage III) gaan pas in op 2 december 2027.

Tegelijkertijd keurde de **Amerikaanse Senaat** een pakket AI-chip exportcontrolwetten goed, gericht op de chips van Nvidia. Beide kamers moeten nog tot overeenstemming komen.

Voormalige medewerkers van **OpenAI en Anthropic** legden verklaringen af dat veiligheidsnormen werden versoepeld onder concurrentiedruk — een claim waar beide bedrijven niet volledig op hebben gereageerd.

*Bronnen: [EU AI Act implementatietijdlijn](https://artificialintelligenceact.eu/implementation-timeline/), [EC – verbod nudification apps](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply), [TechCrunch – veiligheidsallegaties](https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/)*

---

## 🔐 Security & Risk

**Golven van AI-aanvallen op overheidssites**: Mid-december rapporteerden securitybedrijven dat een autonoom hacking-tool genaamd **Artex** minstens 80 Amerikaanse overheidssystemen trof via CVE-2026-142748 (Microsoft webserver). Naar schatting 1.800 federale .gov-servers zijn nog steeds niet gepatcht.

**AI-Hulud-worm** richt zich specifiek op agentische systemen: de worm manipuleert configuratiebestanden die AI-agents inladen bij elke nieuwe sessie. Inmiddels in 385 repositories actief. Dit is een nieuw aanvalspatroon dat de dreiging voor agentic AI-deployments vergroot.

**Cryptografie-zorgen**: De NSA en andere instanties waarschuwden dat recente AI-vorderingen bepaalde encryptie kunnen verzwakken. OpenAI en Anthropic blokkeren beide actief gebruik van hun modellen voor het onderzoeken van encryptiekwetsbaarheden — een pragmatische maar paternistische maatregel zonder bewijs van een concrete exploit.

**Patchingstrategie**: VentureBeat meldde dat drie bedrijven werden aangevallen via een Apereo CAS-lek dat 26 dagen eerder al was gepatcht — de tijdsdynamiek van patching versus aanvalsvectoren is kritischer dan ooit.

*Bronnen: [TechCrunch – AI-aanvallen overheidssites](https://techcrunch.com/2026/12/14/a-fresh-wave-of-ai-led-hacks-hit-dozens-of-u-s-government-websites/), [TechCrunch – aanvallen op coding agents](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/), [TechCrunch – cryptografie](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/), [VentureBeat – AI-aanvallen patchingstrategie](https://venturebeat.com/security/ai-assisted-attacks-breached-3-companies-likely-through-a-flaw-fixed-weeks-earlier-when-can-cisos-afford-to-delay-a-patch)*

---

## 📈 Markt & Adoptie

**Gartner rangschikking (15 december 2026)**: Google leidt in meer categorieën dan de overige hyperscalers, waaronder agentic AI, cybersecurity en data-governance. Microsoft voert de boventoon bij AI voor professionele diensten en engineeringtools. AWS scoort op modelsdiversiteit. Azure is het meest gebruikte primaire AI-platform in enterprises (26%), gevolgd door Google Cloud (19%) en AWS (12%).

De gecombineerde capex van Google, Microsoft en AWS voor AI-infrastructuur bedraagt dit jaar meer dan **$500 miljard**. Tegelijkertijd signaleert VentureBeat dat bedrijven AI-rekencapaciteit betalen die ze feitelijk niet gebruiken — de volgende contractronde kan zorgen voor een herschikking van waar AI draait.

**Anthropic's marktwaarde** steeg 12% tot boven de $2 biljoen. Tegelijkertijd kondigde het bedrijf aan dat Claude niet meer mag worden gebruikt voor het pretrainen van nieuwe AI-modellen — een strategische beperking die Anthropic positioneert als partner in gebruik, niet als grondstof voor concurrentie.

*Bronnen: [CIO Dive – Gartner ranking Google](https://www.ciodive.com/news/google-leads-integrated-ai-providers-gartner/885961/), [VentureBeat – enterprise AI-compute](https://venturebeat.com/infrastructure/companies-are-paying-for-ai-compute-they-dont-use-their-next-capacity-renewal-could-change-where-ai-runs)*

---

## 💡 Ctac-relevantie

**EU AI Act compliance is nu urgent werk, geen later-zorg.** De transparantieverplichtingen van Artikel 50 zijn actief. Klanten in overheid, finance en zorg zullen moeten aantonen dat AI-gegenereerde content correct wordt gelabeld — hier ligt een directe advieskans voor Ctac.

**Agentic AI-security wordt een aparte dienst.** De AI-Hulud-worm illustreert dat agentische AI-deployments specifieke securitymaatregelen vereisen die buiten de standaard SAST/DAST-toolchain vallen. Organisaties die nu agents deployen — ook Ctac's klanten — zijn blootgesteld als er geen agent-specifieke review is ingericht. Dit is een propositie-kans.

**Open-source agentic modellen democratiseren de markt.** DeepSeek V4.1 en Meta Muse Glimmer 1.5 verlagen de drempel voor on-premise of edge-AI-deployments sterk. Voor klanten met data-soevereiniteitsvereisten (overheid, zorg) wordt dit snel een reëel alternatief voor Azure/Google-hosted AI. Ctac doet er goed aan dit landschap scherp te volgen.

---

## 📚 Bronnen & verder lezen

- [OpenAI GPT-6 Astra aankondiging](https://openai.com/index/gpt-6-astra/)
- [TechCrunch – Claude stembediening (17 dec)](https://techcrunch.com/2026/12/17/claude-will-now-let-you-trigger-tasks-and-write-emails-by-voice/)
- [TechCrunch – OpenAI live video chat (18 dec)](https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/)
- [VentureBeat – DeepSeek V4.1-Flash-1214](https://venturebeat.com/technology/deepseek-v4-1-flash-1214-arrives-as-open-weights-under-mit-license-with-autonomous-desktop-control)
- [VentureBeat – Meta Muse Glimmer 1.5](https://venturebeat.com/technology/metas-muse-glimmer-1-5-brings-offline-ai-coding-agents-to-a-32gb-macbook-pro-and-high-end-windows-pcs)
- [TechCrunch – Mistral nieuwe modellen (17 dec)](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/)
- [VentureBeat – Anthropic Model 7](https://venturebeat.com/security/everything-we-know-so-far-about-anthropics-powerful-internal-model-7)
- [EU AI Act implementatietijdlijn](https://artificialintelligenceact.eu/implementation-timeline/)
- [EC – verbod nudification apps (2 dec)](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply)
- [TechCrunch – AI-aanvallen overheidssites (14 dec)](https://techcrunch.com/2026/12/14/a-fresh-wave-of-ai-led-hacks-hit-dozens-of-u-s-government-websites/)
- [TechCrunch – aanvallen op coding agents (15 dec)](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)
- [TechCrunch – cryptografie OpenAI/Anthropic (5 dec)](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)
- [TechCrunch – veiligheidsallegaties (16 dec)](https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/)
- [CIO Dive – Gartner AI-ranking Google leads (dec)](https://www.ciodive.com/news/google-leads-integrated-ai-providers-gartner/885961/)
- [VentureBeat – enterprise AI-compute overcapaciteit](https://venturebeat.com/infrastructure/companies-are-paying-for-ai-compute-they-dont-use-their-next-capacity-renewal-could-change-where-ai-runs)
- [VentureBeat – The Great Cryptography Crisis of 2026](https://venturebeat.com/security/the-great-cryptography-crisis-of-2026-whats-happening-and-what-should-you-do-about-it)
