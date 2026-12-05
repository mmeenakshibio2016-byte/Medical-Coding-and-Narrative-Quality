# Medical Coding and Narrative Quality

Training exercise using the fictional, de-identified cases in the [supplied intake file](https://edvyro.in/datasets/source-materials/pv-case-intake-sample.csv). The case facts below are reproduced without adding clinical information. This is not medical advice or a real safety assessment.

## Normalization and coding

Product name is normalized consistently as **Velunex**. The source does not report a generic/active ingredient, strength, dose, route, or indication; these are recorded as **not reported**, not inferred. No coding dictionary or version was supplied, so event mappings below are provisional display-term mappings and must be checked against the terminology version required by the recipient before formal use.

| Case | Product | Dose / route / indication | Reported event | Normalized event term | Onset after use |
| --- | --- | --- | --- | --- | --- |
| PV-101 | Velunex | Not reported / not reported / not reported | Nausea | Nausea | 3 hours |
| PV-102 | Velunex | Not reported / not reported / not reported | Loss of consciousness | Loss of consciousness | 2 days |
| PV-103 | Velunex | Not reported / not reported / not reported | Mild rash | Rash (reported intensity: mild) | 4 days |
| PV-104 | Velunex | Not reported / not reported / not reported | Appendicitis | Appendicitis | 3 weeks |

The event term is retained where the reported wording already expresses the event concept. For PV-103, “mild” is kept as a reported intensity qualifier rather than incorporated into the event concept. No product code or event code is assigned because no coding dictionary/version or product identifier was provided.

## Case narratives

- **PV-101:** A 34-year-old female in India was reported to have nausea 3 hours after Velunex use. The patient recovered; the report states the case was not serious. No concomitant products were reported. Dose, route, indication, and event intensity were not reported.
- **PV-102:** A 61-year-old male in India was reported to have loss of consciousness 2 days after Velunex use. The patient was recovering and had an emergency hospital admission. Concomitant information is unknown. Dose, route, indication, and event intensity were not reported.
- **PV-103:** A 27-year-old female in Great Britain was reported to have a mild rash 4 days after Velunex use. The patient recovered; the report states the case was not serious. No rechallenge was reported. Dose, route, indication, and concomitant-product information were not reported.
- **PV-104:** A female patient in India, with age not reported, was reported to have appendicitis 3 weeks after Velunex use. The patient recovered and was hospitalised. Medical history was incomplete. Dose, route, indication, and event intensity were not reported.

## Explanation and limits

Narratives follow the reported timing, event, and outcome in chronological order. “Not reported,” “unknown,” and “incomplete” are kept distinct. Seriousness follows the source's labels and hospitalization notes; symptom intensity is not inferred from seriousness. The reported timing alone does not establish that Velunex caused an event. Verify terminology against the required dictionary and version before using these mappings in a formal report.
