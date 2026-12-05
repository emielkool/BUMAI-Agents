---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-05
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 5 december 2026

## 🔑 Highlights van de dag

- **EU AI Act: 2 december-deadline actief** – Verbod op nudification-apps en CSAM-generatie geldt nu; ook de overgangsperiode voor machine-leesbare markering van AI-output (Art. 50) is verlopen. Organisaties zonder watermarking-implementatie lopen direct handhavingsrisico.
- **AWS re:Invent: Ergo + SPIFFE-identiteit voor agents** – Amazon lanceerde open-weight model Ergo (1,1 biljoen parameters, 1M-token context) én een preview van IAM workload identity op SPIFFE-basis: elke AI-agent krijgt een unieke cryptografische identiteit in plaats van gedeelde langlopende API-sleutels.
- **MiniMax M4: grootste Chinese open-weight model ooit** – 2,74 biljoen parameters; versnelt de democratisering van frontier-schaal inferentie buiten de westerse labs.
- **Anthropic vertraagt volgend frontier model** – Pretraining verschoven naar minstens januari voor extra veiligheidswerk. Tegelijkertijd vond Claude een theoretische methode om lattice-cryptografie te breken — nog niet praktisch bruikbaar, maar relevant voor de post-quantum discussie.
- **OpenAI-inkomsten stagneren** – Revenue stagneert rond $50 miljard annualized (WSJ), onder interne groeiverwachtingen — ondanks sterke marktpositie en GPT-6 Cyber nu beschikbaar via Amazon Bedrock.

## 🧠 Technologie & Modellen

**Amazon Ergo** (AWS re:Invent, 1 december) is het opvallendste nieuws: 1,1 biljoen parameters, open-weight, gepositioneerd voor coding en multi-step reasoning, 1 miljoen tokens context. Samen met de Trainium3SR inferentiechip maakt dit van Amazon een serieuze model-aanbieder, niet alleen cloud-host.

**MiniMax M4** (Shanghai, 3 december) is met 2,74 biljoen parameters het grootste open-weight model van Chinese origine tot nu toe. Dit verdubbelt de schaal van wat beschikbaar is buiten de westerse labs.

**Google MedGemma 2** (3 december): open healthcare-model met native medical tool calling en source grounding. Direct relevant voor zorgklanten die on-premise of hybride AI zoeken.

**Anthropic Claude Science** (4 december): AI-werkbank voor wetenschappers, gericht op data-analyse, hypothesevorming en literatuuronderzoek — onderdeel van Anthropic's enterprise-uitbreiding.

**Google Gemini 4 Live** (2 december): real-time multimodale interactie in Gemini App, AI Studio en API, inclusief live vertaalfunctionaliteit.

Bronnen: [opper.ai model tracker](https://opper.ai/model-releases) · [aienews.org 4 dec](https://aienews.org/digest/2026-12-04/) · [dentro.de AI news](https://dentro.de/ai/news/)

## 🏛️ Governance & Ethiek

**EU AI Act: de 2 december-deadline is gepasseerd.** Twee concrete gevolgen:

1. Verbod op AI-gegenereerde non-consensuele seksuele inhoud en CSAM geldt nu (Verordening 2026/1744). Platforms en leveranciers die zulke systemen draaien, zijn strafbaar.
2. De overgangsperiode voor machine-leesbare markering van synthetische output (Art. 50 lid 2) is verlopen. Wie geen watermarking of metadata-markering heeft, is nu non-compliant.

Positieve update: Annex III high-risk verplichtingen (HR-systemen, kredietscoring) zijn via de Digital Omnibus verschoven naar 2 december 2027. Dat biedt meer implementatieruimte.

**Post-quantum cryptografie**: Amazon, Anthropic, Google, Microsoft en OpenAI steunen gezamenlijk de NIST-aanbeveling om versneld over te stappen op post-quantum encryptie — extra urgent nu Anthropic's Claude een theoretische aanvalsvector vond op lattice-cryptografie.

Bronnen: [EC persbericht nudification-verbod](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply) · [bernitsaslaw.com EU AI Act 2026](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027) · [casrai.org Art. 50 deadline](https://casrai.org/news/eu-ai-act-december-2-article-50-synthetic-content-marking-deadline-2026)

## 🔐 Security & Risk

**AWS IAM workload identity** (preview, 4 december): elke AI-agent en workload krijgt een SPIFFE-gebaseerde cryptografische identiteit — geen gedeelde langlopende API-sleutels meer. Dit is een directe architecturele verbetering tegen privilege escalation en laterale bewegingen via gecompromitteerde agents.

**Prompt injection** blijft de dominante aanvalsvector. EchoLeak — een zero-click prompt injection in Microsoft 365 Copilot — kan stille data-exfiltratie veroorzaken via verbindingen met interne databases. Organisaties die Copilot uitrollen, moeten dit risico expliciet adresseren in hun architectuur en governance.

**Handelspolitiek**: het Amerikaanse Commerce Department sloot een maag waarmee Chinese AI-labs US-chips konden gebruiken via remote datacenters buiten exportcontroles. Gevolgen voor de supply chain van AI-infrastructuur in de EU zijn nog onduidelijk.

**Nvidia** meldde een material weakness in financiële controls en miste de deadline voor de 10-Q-filing. Geen directe AI-securitykwestie, maar ondermijnt het vertrouwen in de governance van de dominante AI-chipmaker.

Bronnen: [aviatrix.ai enterprise AI security](https://aviatrix.ai/threat-research-center/emerging-enterprise-security-risks-of-ai-2026/) · [cycode.com EchoLeak/AI security](https://cycode.com/blog/ai-security-vulnerabilities/) · [aiagentstore.ai week 3 dec](https://aiagentstore.ai/ai-agent-news/this-week)

## 📈 Markt & Adoptie

**OpenAI's groei hapert**: revenue stagneert rond $50 miljard annualized, terwijl intern hogere targets golden (WSJ). Tegelijkertijd meldde de president IPO-gereedheid in 2027. Nuancevol signaal: sterke positie, maar toenemende concurrentiedruk van open-weight modellen en Google.

**Anthropic Claude Frontier Academy**: $100 miljoen om 10.000 "Frontier Deployed Engineers" op te leiden vóór eind 2027. Dit is een strategische zet om competitie te winnen via developer-ecosysteem, niet alleen via modelkwaliteit.

**General Catalyst – $500M naar Aries Global** voor een AI-rollupstrategie: consolidatie van AI-startups. Dit illustreert hoe durfkapitaal nu sectorale consolidatie financiert in plaats van individuele startups.

**Apple Siri-bezuiniging**: dagelijkse requestlimiet gedaald van 320 naar 20 in iOS 27.3 beta. Dit suggereert kostenproblemen bij on-device inferentie, of een bewuste positionering weg van de frontier-AI race.

**Google beperkt Workspace MCP-toegang**: agents die Workspace-data willen lezen, moeten vanaf 1 februari 2027 Google-hosted MCP-servers gebruiken. Vergroot Google's controle over de agent-stack.

Bronnen: [ai2roi.substack.com 4 dec](https://ai2roi.substack.com/p/ai-to-roi-news-and-analysis-december) · [distillintelligence.com briefing 4 dec](https://www.distillintelligence.com/briefings/ai-leaders-2026-12-04) · [aiagentstore.ai](https://aiagentstore.ai/ai-agent-news/this-week)

## 💡 Ctac-relevantie

**EU AI Act compliance is nu urgent voor klanten.** De 2 december-deadline voor Art. 50-markering is verstreken. Ctac kan klanten in finance, zorg en overheid helpen met een gerichte compliance-audit: welke AI-outputs worden gegenereerd en zijn die machine-leesbaar gemarkeerd? Dit is een directe adviesopdracht die nu actueel is.

**AWS IAM workload identity is een ontwerpprincipe voor nieuwe agent-deployments.** Als Ctac AI-agentarchitecturen bouwt voor klanten (op AWS of hybrid), moet SPIFFE-gebaseerde identiteit als standaard worden meegenomen. Dit voorkomt audit-problemen en versterkt de securitypropositie van de AI-unit.

**Open-weight modellen op frontier-schaal** (Ergo 1,1T, MiniMax M4 2,74T) maken on-premise of private-cloud deployments van krachtige AI steeds realistischer. Voor klanten met strenge datavereisten (overheid, zorg) is dit argument nu aanmerkelijk sterker dan een jaar geleden.

**Anthropic's modelvertraging voor veiligheid** is geen alarmsignaal maar een sign of maturity: een frontier-lab dat bewust inlevert op snelheid voor veiligheid bouwt meer vertrouwen bij enterprise-klanten. Voor Ctac's positionering van Claude-gebaseerde oplossingen is dit positief te framen.

## 📚 Bronnen & verder lezen

- [EU ban on AI nudification apps – Europese Commissie](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply)
- [EU AI Act in 2026: Enforcement and Outlook – bernitsaslaw.com](https://www.bernitsaslaw.com/2026/12/02/the-eu-ai-act-in-2026-from-enforcement-to-the-digital-omnibus-outlook-for-2027)
- [Art. 50 marking deadline 2 december – CASRAI](https://casrai.org/news/eu-ai-act-december-2-article-50-synthetic-content-marking-deadline-2026)
- [AI Model Release Tracker – opper.ai](https://opper.ai/model-releases)
- [AI News 4 december – aienews.org](https://aienews.org/digest/2026-12-04/)
- [AI to ROI News 4 december – ai2roi.substack.com](https://ai2roi.substack.com/p/ai-to-roi-news-and-analysis-december)
- [AI Agents Week 3 december – aiagentstore.ai](https://aiagentstore.ai/ai-agent-news/this-week)
- [Enterprise AI Security Risks 2026 – aviatrix.ai](https://aviatrix.ai/threat-research-center/emerging-enterprise-security-risks-of-ai-2026/)
- [EchoLeak / AI security vulnerabilities – cycode.com](https://cycode.com/blog/ai-security-vulnerabilities/)
- [AI Leaders Weekly Briefing 4 dec – distillintelligence.com](https://www.distillintelligence.com/briefings/ai-leaders-2026-12-04)
- [dentro.de AI news December 2026](https://dentro.de/ai/news/)
