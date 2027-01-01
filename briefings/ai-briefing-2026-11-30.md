---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-11-30
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 30 november 2026

## 🔑 Highlights van de dag

- **GPT-6.2 Astra & Sol live in API** – OpenAI's nieuwste frontier-modellen zijn beschikbaar voor developers. Astra focust op redeneren en coderen, Sol op snelheid en kostprijs. Minder baanbrekend dan GPT-6, maar relevant voor enterprise-integraties.
- **EU AI Act deadline 2 december** – Morgen treedt een nieuw verbod in werking op AI-systemen die niet-consensuele seksuele beeldcontent of CSAM genereren. Dit is de eerste echte handhavingsdeadline na augustus 2026.
- **NL bedrijfsgebruik AI verdubbeld: 41%** – CBS meldt een verdubbeling in een jaar. Maar een NovA/SEO-monitor concludeert dat bedrijven AI primair inzetten voor bestaande processen, niet voor baanbrekende innovatie. Adoptie en echte transformatie zijn twee verschillende dingen.
- **Prompt injection CVEs in Copilot & Cursor** – Ernstige kwetsbaarheden (CVSS tot 9.8) in Microsoft Copilot, GitHub Copilot en Cursor IDE zijn aangetoond. Dit raakt vrijwel elke development-omgeving direct.
- **Scheuren in AI-bestedingsboom** – TechCrunch signaleert dat de vraag naar AI-capaciteit mogelijk geconcentreerd is bij een kleine groep klanten, niet breed enterprise. Capex van >$740 miljard door Big Tech roept vragen op over houdbaarheid.

---

## 🧠 Technologie & Modellen

**OpenAI GPT-6.2 (Astra & Sol) – 17 november**
Twee nieuwe modelvarianten zijn beschikbaar in de OpenAI API: Astra voor frontier reasoning en coding, Sol als snellere/goedkopere variant. Op 23 november rolde een ChatGPT-geoptimaliseerde versie uit naar betaalde tiers. Op 24 november volgden healthcare-configuraties. Dit is incrementele verbetering op GPT-6, geen doorbraak.
→ [OpenAI DevDay 2026 Recap](https://openai.com/index/devday-2026-recap/)

**Google Gemini 4 Neon – 18 november**
Gepositioneerd als frontier-kwaliteit tegen lagere kosten ($3 input / $15 output per miljoen tokens), met een context-window van 1 miljoen tokens. Staat #3 op de Artificial Analysis Intelligence Index. Interessant als alternatief voor Azure OpenAI, met name in Google Cloud-omgevingen.
→ [Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

**Microsoft Ignite 2026 – 17 november**
Microsoft introduceerde Code 2, een nieuwe familie van agentische coderingsmodellen, en koppelde Microsoft Foundry aan Azure Kubernetes Service voor enterprise AI-infrastructuur. GPT-6.2 wordt beschikbaar in Foundry.
→ [Ignite 2026: Building the frontier ecosystem](https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/)

**Anthropic Claude Fable 5.2 / Mythos 5.2 / Haiku 5.5**
Anthropic publiceerde meerdere modelupdates in november. Fable 5.2 en Mythos 5.2 zijn de meest capabele varianten. Haiku 5.5 positioneert zich als snel en goedkoop. Timing samenvallend met Anthropic's IPO-roadshow (gestart 10 november).
→ [Anthropic Newsroom](https://www.anthropic.com/news)

---

## 🏛️ Governance & Ethiek

**EU AI Act: verbod per 2 december 2026**
Morgen gaat een nieuw verbod in op AI-systemen die niet-consensuele seksuele beeldcontent of CSAM genereren. Dit is een concrete handhavingsdeadline die organisaties verplicht hun AI-tools te screenen.

**AI Board – 10e vergadering (18 november, Brussel)**
Het AI Board, nu onder Iers voorzitterschap, keurde nieuwe huishoudelijke regels goed, waaronder een tweejarig gekozen voorzitterschap. De governance-structuur rondom de EU AI Act wordt volwassener.

**Digital Omnibus – deadline Annex III verschoven**
De deadline voor hoog-risico AI-systemen (Annex III) is via de Digital Omnibus (Verordening 2026/1744) verschoven naar 2 december 2027. Enige ademruimte voor organisaties die nog moeten voldoen.
→ [EU AI Act Timeline 2026](https://alicelabs.ai/en/insights/eu-ai-act-timeline-2026)

**Nederland: kabinet AI-visie 'Kiezen voor AI voor iedereen'**
Het kabinet keurde op 6 november een brede AI-visie goed op drie pijlers: verantwoorde ontwikkeling, toegang en veiligheid. Er wordt nagedacht over een nationaal AI-veiligheidsinstituut, maar Nederland blijft afhankelijk van buitenlandse infrastructuur.
→ [Computable – Kabinet wil AI-ontwikkeling meer sturen](https://www.computable.nl/2026/11/06/kabinet-wil-ai-ontwikkeling-meer-sturen/)
→ [NOS – Nederland zal afhankelijk blijven](https://nos.nl/artikel/2638296-kabinet-wil-meer-met-ai-maar-nederland-zal-afhankelijk-blijven)

---

## 🔐 Security & Risk

**Prompt injection CVEs: Copilot en Cursor kwetsbaar**
Onderzoekers tonen aan dat Microsoft Copilot (CVSS 9.3), GitHub Copilot (CVSS 9.6) en Cursor IDE (CVSS 9.8) in 2025–2026 ernstige prompt injection-kwetsbaarheden bevatten. Voor elke organisatie die coding assistants gebruikt is dit een direct risico.
→ [AI Coding Assistants Prompt Injection 2026](https://dev.to/nlocoding/ai-coding-assistants-prompt-injection-attacks-2026-security-outlook-58di)

**"Lethal trifecta" voor agentic AI**
Airia beschrijft een risicopatroon dat organisaties moeten herkennen: een AI-agent die (1) toegang heeft tot privédata, (2) onvertrouwde invoer verwerkt én (3) externe verzoeken kan doen. Als alle drie aanwezig zijn, is het systeem structureel kwetsbaar voor indirecte injection.
→ [Airia – AI Security in 2026](https://airia.com/blog/ai-security-in-2026-prompt-injection-the-lethal-trifecta-and-how-to-defend/)

**Memory poisoning (Lakera AI, november 2026)**
Nieuw onderzoek toont aan dat AI-agents met langetermijngeheugen kwetsbaar zijn voor vergiftiging via gecorrumpeerde databronnen, met blijvende effecten op beslissingen van het agent.

**EU AI Act verplicht robuustheidstests**
De Annex III compliance-verplichting (deadline dec 2027) vereist aantoonbare robuustheidstests tegen prompt injection. Dit maakt security-testing van AI-systemen een compliancevraagstuk.

---

## 📈 Markt & Adoptie

**Microsoft AI-omzet: $37 mrd annualized run rate (+123% YoY)**
Microsoft rapporteerde in Q3 2026 explosieve groei in AI-inkomsten. Copilot-gebruik groeit sterk. Azure + Foundry worden dieper geïntegreerd voor enterprise AI-deployments.
→ [CIO Dive – Microsoft booming AI](https://www.ciodive.com/news/Microsoft-Google-booming-AI/873258/)

**SAP Business AI Platform: alles onder één dak**
SAP unificeert Business Technology Platform, Data Cloud en AI-aanbod. Partnerships met Google Cloud (Joule ↔ extern agent-to-agent), AWS en Snowflake breiden de integratiemogelijkheden uit.
→ [CIO Dive – SAP aims to build AI at scale](https://www.ciodive.com/news/SAP-build-ai-scale-enterprise/826284/)

**Scheuren in de AI-bestedingsboom**
TechCrunch signaleert dat de enorme capex-uitgaven van Big Tech (>$740 mrd in 2026) mogelijk niet worden gedragen door brede enterprise-adoptie, maar door een concentratie bij grote hyperscaler-klanten. Dit is een waarschuwingssignaal voor verwachtingen op korte termijn.
→ [TechCrunch – Cracks are emerging in the AI spending boom](https://techcrunch.com/2026/10/30/cracks-are-emerging-in-the-ai-spending-boom/)

**Nederland: hekkensluiter in AI-verzekering**
Hiscox-onderzoek toont dat Nederlandse bedrijven van negen Europese landen het minst verzekerd zijn tegen AI-risico's. Terwijl adoptie verdubbelt, blijft risicobewustzijn achter.
→ [Computable – AI-gebruik NL-bedrijven verdubbelt](https://www.computable.nl/2026/11/26/kort-ai-gebruik-onder-nl-bedrijven-verdubbelt-nederland-hekkensluiter-ai-verzekering-en-meer/)

---

## 💡 Ctac-relevantie

**1. Security als direct klantgesprek**
De prompt injection CVEs in GitHub Copilot, Microsoft Copilot en Cursor IDE (CVSS tot 9.8) raken vrijwel alle development-klanten van Ctac. Dit is een concrete aanleiding voor een gesprek over AI security governance: beleid rondom coding assistants, sandboxing van agents, en robuustheidstests. Combineer dit met de "lethal trifecta"-framework van Airia als gesprekskapstok.

**2. EU AI Act compliance als propositie**
De deadline van 2 december morgen en de verplaatste Annex III-deadline (dec 2027) geven Ctac een concreet haakje: welke klanten weten of hun AI-systemen onder hoog-risico vallen? Wie heeft een impactanalyse gedaan? Dit is advisory-werk dat nu urgent wordt, met name voor klanten in overheid, zorg en finance.

**3. SAP Business AI Platform – kans voor bestaande SAP-klanten**
De unificatie van het SAP AI-platform biedt directe kansen: Ctac kan SAP-klanten helpen Joule te activeren, agent-to-agent-integraties met Azure/Google op te zetten, en data via SAP Business Data Cloud te ontsluiten. Dit is geen hype — dit staat nu op de roadmap van SAP.

**4. AI-adoptie vs. transformatie in NL**
De CBS-meting (41% AI-gebruik, verdubbeld) klinkt positief, maar de innovatiemonitor toont dat bedrijven AI primair gebruiken om bestaande processen te verbeteren. Ctac's propositie kan zich onderscheiden door te focussen op echte transformatie en meetbare businessimpact — niet het installeren van een tool, maar het herontwerpen van een proces.

---

## 📚 Bronnen & verder lezen

- [OpenAI DevDay 2026 Recap](https://openai.com/index/devday-2026-recap/)
- [GPT-6 Cyber: Cybersecurity Agents](https://openai.com/index/introducing-gpt-6-cyber/)
- [Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)
- [Microsoft Ignite 2026 – Frontier Ecosystem](https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/)
- [Anthropic Newsroom](https://www.anthropic.com/news)
- [EU AI Act Timeline 2026 – Alice Labs](https://alicelabs.ai/en/insights/eu-ai-act-timeline-2026)
- [EU AI Act – Europese Commissie](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- [Airia – AI Security in 2026: Prompt Injection & Lethal Trifecta](https://airia.com/blog/ai-security-in-2026-prompt-injection-the-lethal-trifecta-and-how-to-defend/)
- [AI Coding Assistants Prompt Injection – DEV Community](https://dev.to/nlocoding/ai-coding-assistants-prompt-injection-attacks-2026-security-outlook-58di)
- [Biggest AI Security Vulnerabilities 2026 – RedFox Sec](https://www.redfoxsec.com/blog/the-biggest-ai-security-vulnerabilities-discovered-in-2026-redfox-cybersecurity)
- [Microsoft AI Revenue Boom – CIO Dive](https://www.ciodive.com/news/Microsoft-Google-booming-AI/873258/)
- [Microsoft Expands Azure Arsenal at Ignite – CIO Dive](https://www.ciodive.com/news/microsoft-expands-azure-arsenal-ignite/875125/)
- [SAP aims to build AI at scale – CIO Dive](https://www.ciodive.com/news/SAP-build-ai-scale-enterprise/826284/)
- [TechCrunch – Cracks in the AI Spending Boom](https://techcrunch.com/2026/10/30/cracks-are-emerging-in-the-ai-spending-boom/)
- [Computable – AI-gebruik NL verdubbelt, hekkensluiter AI-verzekering](https://www.computable.nl/2026/11/26/kort-ai-gebruik-onder-nl-bedrijven-verdubbelt-nederland-hekkensluiter-ai-verzekering-en-meer/)
- [Computable – Kabinet wil AI-ontwikkeling meer sturen](https://www.computable.nl/2026/11/06/kabinet-wil-ai-ontwikkeling-meer-sturen/)
- [NOS – Nederland wil meer AI maar blijft afhankelijk](https://nos.nl/artikel/2638296-kabinet-wil-meer-met-ai-maar-nederland-zal-afhankelijk-blijven)
- [Computable – Bedrijven massaal aan AI, innovatie blijft achter](https://www.computable.nl/2026/11/23/bedrijven-massaal-aan-ai-maar-baanbrekende-innovatie-blijft-achter/)
