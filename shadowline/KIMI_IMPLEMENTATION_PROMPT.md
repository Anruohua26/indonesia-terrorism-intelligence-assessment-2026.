# SHADOWLINE implementation notes for Kimi AI / coding agent

Read the original master prompt PDF and the current SHADOWLINE dashboard code before making changes.

## Build target
Develop a modular, responsive, executive-level OSINT/SOCMINT application for the Ethiopian Airlines Indonesian-crew incident and related Flydubai FZ1073 investigation. Use the PDF's report order, source governance, evidence labels, ACH matrix, incident chronology, actor relationship map, legal analysis, risk/early-warning indicators, scenario analysis, intelligence-gap roadmap and recommendations.

## Evidence and analysis rules
- Preserve distinctions: CONFIRMED, REPORTED, ANALYTICAL ASSESSMENT, HYPOTHESIS, UNVERIFIED, UNKNOWN.
- Record source publisher, title, author where available, event date, publication date, original URL, source class, independence, limitations and confidence.
- Never transform derivative reporting into multiple independent confirmations.
- Never imply that proximity, shared interests, institutional adjacency or hashtags prove coordination.
- Apply ACH qualitatively; show supporting, contradictory and neutral evidence, alternatives, gaps and what would change the assessment. No arbitrary probability percentages.
- Clearly separate aircraft/operator/crew/airspace/immigration/security-permit legal categories.
- Do not infer terrorism or culpability from nationality, religion, ethnicity or political opinion.
- Include public social posts only where lawfully accessible. Do not scrape private accounts, bypass controls, deanonymise people or claim to reverse-engineer proprietary ranking algorithms. Hashtag co-occurrence and visible engagement are not proof of coordination.

## Product and UX
- Desktop left navigation; responsive mobile navigation; section transitions; motion respects prefers-reduced-motion.
- Distinct but coherent visual treatment for each module; dark navy/charcoal, teal/cyan, amber uncertainty and red only for substantiated critical status.
- Use clear iconography, evidence-status chips, searchable source records, clickable institutional graph, interactive timeline, ACH matrix, risk register and decision roadmap.
- Each visualization must include title, legend, source, date, evidence status and limitations.
- Keep the product professional, restrained and accessible. Avoid sensational terrorist-operation imagery or operational details.

## Engineering requirements
- Modular data schema: INCIDENT, ACTOR, RELATIONSHIP, SOURCE, EVIDENCE, HYPOTHESIS, INDICATOR, RECOMMENDATION.
- Separate content/data from UI code.
- Provide self-contained HTML fallback; add optional framework only if it materially improves maintainability.
- Add source export (CSV/JSON), data validation, link-checking report, keyboard navigation, accessibility checks and responsive tests.
- Do not add fake metrics, dummy intelligence or simulated source URLs. Mark any test fixture DEMONSTRATION DATA.
- Do not claim deployment or complete collection until tested and actually published.

## First tasks
1. Audit the PDF requirements against current modules.
2. Verify every current source and seek missing primary sources.
3. Expand the evidence register and provenance.
4. Complete missing report modules and improve visualisations.
5. Test mobile, desktop, keyboard, links, console errors and source-data traceability.
6. Report exactly what is complete, incomplete, and unsupported by public evidence.
