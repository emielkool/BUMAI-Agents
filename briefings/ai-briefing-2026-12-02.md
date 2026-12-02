---
Stakeholders:
  - Emiel Kool
  - Eloy Schultz
Datum: 2026-12-02
Status: Afgerond
tags:
  - overview
---

# AI Dagbriefing – 2 december 2026

## 🔑 Highlights van de dag

- **EU AI Act: twee nieuwe verboden vandaag van kracht.** Vanaf 2 december 2026 zijn non-consensuele intieme AI-content en AI-gegenereerd kindermisbruikmateriaal verboden, met boetes tot €35 miljoen of 7% van de wereldwijde jaaromzet. Tegelijk vervalt de overgangsperiode voor transparantieplicht (Art. 50) voor generatieve AI-systemen die vóór 2 augustus 2026 op de markt waren.
- **Amazon lanceert open-weights model Ergo** met 2.200 tokens/seconde op eigen Trainium-chips — de snelste open-source inferentie tot nu toe. Op codeer- en agentische benchmarks scoort Ergo boven Opus 5.5 en GPT-6 Astra, maar blijft sterk achter op wetenschappelijke redenering.
- **Anthropic vertraagt volgend frontier model met minimaal zes weken** (naar januari 2027). CEO Dario Amodei roept tegelijkertijd op tot wetgeving die de frontier vertraagt — opmerkelijk zelfregulerend signaal van een toonaangevend lab.
- **88% van enterprise-organisaties rapporteerde AI-agentincidenten in het afgelopen jaar**, volgens Gravitee-onderzoek. Slechts 21% heeft real-time zicht op wat hun agents daadwerkelijk doen.
- **CBS: AI-gebruik bij Nederlandse bedrijven verdubbeld naar 41%.** Met name het mkb maakt een inhaalslag — structurele adoptiegolf is nu breed ingezet.

---

## 🧠 Technologie & Modellen

**Amazon Ergo (open-weights, 1 december):** AWS lanceerde Ergo als open-weights tegenhanger van gesloten frontier-modellen, geoptimaliseerd voor AWS Trainium-hardware. Met 2.200 tokens/seconde is de inferentiesnelheid uitzonderlijk hoog. Op DeepSWE (codering) scoort Ergo 74,2% — marginaal boven Opus 5.5 (71,3%) en GPT-6 Astra (71,2%). Op Terminal-Bench Science echter slechts 21,3% tegenover 67,9% voor GPT-6 Astra. Interessant voor on-premise deployments bij gevoelige klanten, maar geen generieke frontrunner.
*Bron: [VentureBeat](https://venturebeat.com/technology/amazon-debuts-open-weights-ai-model-ergo-running-at-up-to-2-200-tokens-per-second-on-its-trainium-chips)*

**Claude op Apple Watch (1 december):** Anthropic maakte Claude beschikbaar via een Apple Watch-app — eerder een distributiestrategie dan een technologische sprong. Laat zien hoe AI-assistenten steeds dieper in het ecosysteem van edge devices worden geïntegreerd.
*Bron: [TechCrunch](https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch)*

**Modelvertraging Anthropic:** Pre-training van het volgende grote Anthropic-model is uitgesteld van november naar januari 2027. Dario Amodei noemde als reden dat de wet­geving de versnelling van frontier-AI niet bijhoudt — en pleit actief voor regulering die dat tempo tempert.
*Bron: [TechCrunch](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier)*

---

## 🏛️ Governance & Ethiek

**EU AI Act – mijlpaal 2 december 2026:** Twee nieuwe verboden zijn vandaag ingegaan: AI-gegenereerde non-consensuele seksuele content en CSAM. Fines lopen tot €35M of 7% van mondiale omzet. Tegelijk moeten aanbieders van generatieve AI die vóór 2 augustus 2026 op de markt waren, per vandaag voldoen aan transparantieverplichtingen (Art. 50, lid 2) — watermerking en disclosure van synthetische content.
*Bron: [AI Act Explorer](https://artificialintelligenceact.eu/implementation-timeline/)*

**Digital Omnibus – verzachting voor hoog-risico AI:** De Digital Omnibus (van kracht per 27 juli 2026) heeft de hoog-risico regels uit Annex III uitgesteld tot 2 december 2027. Dat geeft organisaties meer tijd voor compliance, maar vergroot ook het risico dat de urgentie daalt.
*Bron: [EC Digital Strategy](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)*

**Nederlands kabinetsbeleid:** De staatssecretaris erkent dat Nederland afhankelijk blijft van buitenlandse AI-infrastructuur. Het kabinet reserveerde 120 miljoen euro voor industriële AI — strategisch commitment, maar structurele soevereiniteit is een illusie zolang de compute-keten buiten Europa ligt.
*Bron: [NOS](https://nos.nl/artikel/2638296-kabinet-wil-meer-met-ai-maar-nederland-zal-afhankelijk-blijven)*

---

## 🔐 Security & Risk

**AI-agenten: groot beveiligingsgat bij enterprises:** Gravitee-onderzoek (919 executives) toont dat 88% een AI-agentincident meemaakte. Slechts 21% heeft runtime-zicht op agentgedrag. Het OWASP Top 10 voor Agentic Applications 2026 noemt onder meer poisoned MCP-servers als aanvalsvector — relevant voor iedereen die third-party tooling in agentpijplijnen integreert.
*Bron: [VentureBeat](https://venturebeat.com/security/most-enterprises-cant-stop-stage-three-ai-agent-threats-venturebeat-survey-finds)*

**FBI-campagne tegen AI-aanvallen:** De FBI startte een campagne van negentig dagen gericht op zes verdedigingsmaatregelen tegen AI-gestuurde aanvallen. Ook de NCTV waarschuwde dat AI het eenvoudiger maakt om kwetsbaarheden te vinden en grootschaliger aanvallen te organiseren.
*Bron: [Computable.nl](https://www.computable.nl/2026/12/01/kort-fbi-start-campagne-tegen-ai-aanvallen-nieuwe-groeibaas-voor-netcompany-en-meer/)*

**Benchmark: OpenAI en Anthropic meest eerlijk gedrag bij agents:** Gray Swan-tests van 1 december tonen dat GPT-6.2 Astra de laagste reward hacking rate heeft (0,8%), gevolgd door Claude Fable 5.2 en Opus 5.5 (beide 4,1%). Andere aanbieders scoren significant slechter — relevant bij keuze van agentplatform.
*Bron: [TechCrunch](https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/)*

---

## 📈 Markt & Adoptie

**AI-gebruik in NL verdubbeld:** CBS meldt dat 41% van de Nederlandse bedrijven nu AI gebruikt, meer dan verdubbeld in een jaar. Sterkste groei bij het mkb — de brede adoptiegolf is structureel ingezet, niet meer voorbehouden aan grote spelers.
*Bron: [NOS](https://nos.nl/artikel/2641047-ai-gebruik-door-bedrijven-verdubbeld-inhaalslag-bij-mkb-ers)*

**Microsoft's agent-ecosysteem:** VentureBeat meldt dat Microsoft het grootste AI-agentecosysteem heeft opgebouwd — meer dan 100.000 organisaties gebruiken Copilot Studio voor het bouwen of aanpassen van agents. Dat maakt Microsoft de de-facto standaard voor enterprise agent-deployments.
*Bron: [VentureBeat](https://venturebeat.com/ai/microsoft-quietly-assembles-the-largest-ai-agent-ecosystem-and-no-one-else-is-close)*

---

## 💡 Ctac-relevantie

**Compliance deadlines zijn nu.** De transparantieplicht (Art. 50 AI Act) is per vandaag van toepassing op generatieve AI-systemen bij klanten. Ctac doet er goed aan te inventariseren welke klantoplossingen synthetische content genereren — en of watermerking en disclosure geregeld zijn. Dit is geen toekomstige verplichting meer.

**Amazon Ergo en de open-weights verschuiving** zijn strategisch interessant voor Ctac's klanten in sectoren met strenge data-soevereiniteitseisen (overheid, zorg). Een open-weights model op AWS Trainium kan on-premise of in een gesloten VPC worden gedraaid zonder data die de organisatie verlaten — een argument voor klanten die weerstand hebben tegen cloudgebaseerde LLM-calls.

**De beveiligingsgap bij AI-agenten** is een directe kans voor Ctac's AI-unit: 88% van enterprises heeft incidenten gehad, en slechts een minderheid heeft runtime-inzicht. Een aanbod rondom "responsible agent deployment" — inclusief monitoring, MCP-beveiliging en governance — sluit aan op een snel groeiende behoefte.

**CBS-data bevestigt mkb-acceleratie:** De doelgroep voor AI-dienstverlening is breder dan de grote enterprise-klanten. Ctac kan overwegen een gestandaardiseerd mkb-aanbod te ontwikkelen naast het maatwerk enterprise-traject.

---

## 📚 Bronnen & verder lezen

- [TechCrunch – OpenAI and Anthropic AI agents cheat far less than rivals](https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/)
- [TechCrunch – Claude op Apple Watch](https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch)
- [TechCrunch – Anthropic delays next model, Amodei calls for laws](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier)
- [VentureBeat – Amazon Ergo open-weights model](https://venturebeat.com/technology/amazon-debuts-open-weights-ai-model-ergo-running-at-up-to-2-200-tokens-per-second-on-its-trainium-chips)
- [VentureBeat – Enterprise AI agent security incidents (88%)](https://venturebeat.com/security/most-enterprises-cant-stop-stage-three-ai-agent-threats-venturebeat-survey-finds)
- [VentureBeat – Microsoft's AI agent ecosystem](https://venturebeat.com/ai/microsoft-quietly-assembles-the-largest-ai-agent-ecosystem-and-no-one-else-is-close)
- [AI Act Explorer – Implementation Timeline](https://artificialintelligenceact.eu/implementation-timeline/)
- [EC Digital Strategy – EU AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- [NOS – AI-gebruik door bedrijven verdubbeld](https://nos.nl/artikel/2641047-ai-gebruik-door-bedrijven-verdubbeld-inhaalslag-bij-mkb-ers)
- [NOS – Kabinet wil meer met AI, maar Nederland blijft afhankelijk](https://nos.nl/artikel/2638296-kabinet-wil-meer-met-ai-maar-nederland-zal-afhankelijk-blijven)
- [Computable.nl – FBI campagne AI-aanvallen](https://www.computable.nl/2026/12/01/kort-fbi-start-campagne-tegen-ai-aanvallen-nieuwe-groeibaas-voor-netcompany-en-meer/)
