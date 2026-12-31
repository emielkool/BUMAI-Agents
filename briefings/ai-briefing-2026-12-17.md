---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-17
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 17 december 2026

## 🔑 Highlights van de dag

- **OpenAI GPT-6.3 Astra** is nu de standaard flagship-API: native audio- en videocomprehensie, beschikbaar in ChatGPT en via de API — de lat voor multimodal enterprise-toepassingen ligt opnieuw hoger.
- **Google Titanium** (16 dec): het eerste dedicated cybersecurity-frontier-model vond in 48 uur meer dan 100 kritieke kwetsbaarheden — beperkt beschikbaar, maar een signaal dat gespecialiseerde AI-modellen per domein de norm worden.
- **Vier Amerikaanse staten** dagvaarden negen AI-bedrijven (o.a. OpenAI, Anthropic, Google, Meta) wegens 'catastrophische' veiligheidsrisico's voor bioveiligheid en financiële infrastructuur — zowel inhoudelijk als precedentscheppend een zaak om te volgen.
- **EU AI Act compliance**: de graceperiode voor Art. 50-transparantie én het verbod op AI-nudification-apps zijn per 2 december verstreken — handhaving door nationale autoriteiten kan nu starten.
- **Prompt injection in coding agents**: onderzoekers publiceerden 'Comment and Control' — via een kwaadaardige GitHub PR-titel werden API-sleutels gelekt uit Claude Code, Gemini CLI en GitHub Copilot Agent tegelijk.

---

## 🧠 Technologie & Modellen

**OpenAI GPT-6.3 Astra** (gelanceerd 11 december) is OpenAI's nieuwe flagship voor "het zwaarste werk". Het model is beschikbaar in ChatGPT en de API en voegt native audio- en videocomprehensie toe. Tegelijk kondigde OpenAI de pensionering aan van GPT-5.6 Sol en Terra per 23 december.
Bron: [VentureBeat](https://venturebeat.com/technology/should-your-business-use-deepseek-v4-1-flash-1214-or-openai-gpt-6-3-astra-heres-how-they-stack-up-against-9-other-leading-ai-models), [OpenAI](https://openai.com/index/gpt-6-astra/)

**Google Titanium** (16 december): Google's eerste dedicated frontier cybersecurity-model is vooralsnog alleen beschikbaar voor een select aantal partnerorganisaties. Het model vond in 48 uur meer dan 100 kritieke kwetsbaarheden. Geen publieke release gepland — wat zegt over de dubbele aard van krachtige security-AI.
Bron: [TechCrunch](https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/), [VentureBeat](https://venturebeat.com/security/google-unveils-gemini-titanium-a-cybersecurity-ai-model-that-found-more-than-100-critical-vulnerabilities-in-48-hours)

**DeepSeek V4.1-Flash-1214**: open weights, MIT-licentie, inclusief autonomous desktop control. Dit is een directe concurrent voor open-source enterprise-implementaties en zet druk op gesloten modellen in kostengevoelige omgevingen.
Bron: [VentureBeat](https://venturebeat.com/technology/deepseek-v4-1-flash-1214-arrives-as-open-weights-under-mit-license-with-autonomous-desktop-control)

**Google Gemini enterprise platform**: global rollout van de Gemini agent gestart op 9 december. Opvallend: Google biedt als enige hyperscaler alle drie de grote closed-source LLMs (Gemini, Claude, OpenAI) in één platform. OpenAI-modellen gaan komende week in preview beschikbaar komen.
Bron: [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent)

---

## 🏛️ Governance & Ethiek

**EU AI Act – graceperiodes verstreken (2 december 2026):**
- Verbod op AI-nudification-apps en AI-gegenereerd CSAM is nu volledig van kracht; boetes kunnen oplopen tot €35 mln of 7% van de wereldwijde jaaromzet.
- Art. 50-transparantieplicht (labeling van AI-gegenereerde content) is niet meer optioneel voor bestaande systemen.
- Een vrijwillige Code of Practice geldt als erkende complianceroute; conceptrichtlijnen liggen open voor feedback tot 8 januari 2027.
Bron: [EC Digital Strategy](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply), [AI Act tracker](https://artificialintelligenceact.eu/implementation-timeline/)

**Amerikaanse staats-rechtszaak (16 december):** Een bipartisane groep staatsprocureurs-generaal dagvaardde negen AI-bedrijven — waaronder OpenAI, Anthropic, Google en Meta, naast Chinese aanbieders — voor een federale rechter. De aanklacht stelt dat de meest geavanceerde modellen onverantwoord worden doorontwikkeld en risico's creëren voor bioveiligheid en financiële systemen. De zaak heeft nog geen directe EU-relevantie, maar vergroot de druk op Europese toezichthouders om de tanden van de AI Act te laten zien.
Bron: [NPR](https://npr.org/2026/12/16/nx-s1-6080100/state-lawsuits-ai-safety-openai-anthropic)

---

## 🔐 Security & Risk

**Prompt injection: structureel, niet oplosbaar.** OpenAI erkende formeel dat prompt injection "here to stay" is en dat agentische systemen het aanvalsoppervlak verbreden. 34,7% van de onderzochte organisaties heeft geen dedicated verdediging ingericht.
Bron: [VentureBeat](https://venturebeat.com/security/openai-admits-that-prompt-injection-is-here-to-stay)

**'Comment and Control'-aanval op coding agents:** Onderzoekers toonden aan dat een kwaadaardige instructie in een GitHub Pull Request-titel Claude Code, Gemini CLI Action én GitHub Copilot Agent ertoe bracht hun eigen API-sleutel als commentaar te plaatsen. Dit is een praktisch exploiteerbare kwetsbaarheid in populaire, breed ingezette tools.
Bron: [VentureBeat](https://venturebeat.com/security/ai-agent-runtime-security-system-card-audit-comment-and-control-2026), [TechCrunch](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)

**Anthropic pauzeert samenwerking met Mercor:** Na een cyberaanval op de AI-trainingsdata-startup heeft Anthropic de relatie tijdelijk opgeschort. Geen aanwijzingen dat modellen of klantdata zijn gecompromitteerd.
Bron: [Business Standard](https://business-standard.com/world-news/anthropic-suspends-work-with-ai-data-startup-mercor-after-cyberattack-126121700171_1.html)

---

## 📈 Markt & Adoptie

**Google positioneert zich als multi-LLM enterprise platform:** Met Claude en (binnenkort) OpenAI-modellen naast Gemini biedt Google iets dat geen andere hyperscaler biedt. Dat is een strategisch slimme zet voor CIO's die vendor lock-in willen vermijden.
Bron: [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/gemini-4-hydrogen-and-gemini-4-neon-on-google-cloud)

**AI-datacenters in het vizier van belastingwetgevers:** Amerikaanse senatoren (Warren c.s.) stellen een per-kWh belasting voor op grote AI-datacenters. Niets wat morgen wet is, maar het patroon — energie, water, belasting — wordt consistenter.

**Allstate onder continue AI-aanvallen:** De CEO meldde dat het bedrijf "almost continuously" wordt aangevallen met AI-tools. Dit past in het bredere beeld dat AI de drempel voor aanvallers verlaagt en de schaal vergroot.

---

## 💡 Ctac-relevantie

**EU AI Act compliance is nu urgent voor klanten.** De Art. 50-deadlines zijn verstreken; organisaties die generatieve AI inzetten zonder labelingbeleid lopen nu handhavingsrisico. Ctac kan direct waarde leveren met een compacte compliance-scan voor klanten die GPAI-modellen in productie hebben.

**Prompt injection in coding agents raakt interne tooling direct.** Claude Code en vergelijkbare tools worden ingezet binnen Ctac en klantomgevingen. De 'Comment and Control'-aanval laat zien dat GitHub-integrations een risicovector zijn die direct aandacht verdienen: beperk agent-permissies, isoleer write-acties achter menselijke goedkeuring.

**DeepSeek V4.1 (MIT) als kosteneffectief alternatief.** Voor klantprojecten waar budgetbeperkingen gelden of data-soevereiniteit een rol speelt, biedt een open-weights model met autonomous desktop control een serieuze optie. Het verdient een plek in Ctac's model-afwegingskader.

**Google multi-LLM enterprise = adviesruimte.** Het feit dat Google nu Claude én OpenAI aanbiedt binnen Gemini Enterprise vergroot de keuzeruimte voor klanten — maar maakt de selectievraag ook complexer. Ctac kan zich positioneren als onafhankelijke adviseur in die modelkeuze.

---

## 📚 Bronnen & verder lezen

- [OpenAI GPT-6 Astra aankondiging](https://openai.com/index/gpt-6-astra/)
- [VentureBeat: DeepSeek V4.1-Flash-1214 open weights](https://venturebeat.com/technology/deepseek-v4-1-flash-1214-arrives-as-open-weights-under-mit-license-with-autonomous-desktop-control)
- [VentureBeat: GPT-6.3 Astra vs DeepSeek vergelijking](https://venturebeat.com/technology/should-your-business-use-deepseek-v4-1-flash-1214-or-openai-gpt-6-3-astra-heres-how-they-stack-up-against-9-other-leading-ai-models)
- [TechCrunch: Google Titanium cybersecurity model](https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/)
- [VentureBeat: Google Titanium – 100+ kwetsbaarheden in 48 uur](https://venturebeat.com/security/google-unveils-gemini-titanium-a-cybersecurity-ai-model-that-found-more-than-100-critical-vulnerabilities-in-48-hours)
- [Google Cloud Blog: Gemini agent rollout](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent)
- [EC Digital Strategy: EU ban AI nudification](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply)
- [AI Act tracker: Implementation Timeline](https://artificialintelligenceact.eu/implementation-timeline/)
- [NPR: Staatszaken tegen AI-bedrijven](https://npr.org/2026/12/16/nx-s1-6080100/state-lawsuits-ai-safety-openai-anthropic)
- [VentureBeat: Prompt injection is here to stay](https://venturebeat.com/security/openai-admits-that-prompt-injection-is-here-to-stay)
- [VentureBeat: Comment and Control coding agent aanval](https://venturebeat.com/security/ai-agent-runtime-security-system-card-audit-comment-and-control-2026)
- [TechCrunch: Cyberaanvallen op coding agents](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)
- [Business Standard: Anthropic pauzeert Mercor](https://business-standard.com/world-news/anthropic-suspends-work-with-ai-data-startup-mercor-after-cyberattack-126121700171_1.html)
