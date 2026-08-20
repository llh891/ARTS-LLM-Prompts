# ARTS-LLM Prompts

Prompt set used in the **ARTS-LLM** study for tumor burden response assessment, treatment tolerability assessment, and treatment suitability assessment in patients receiving interventional treatment for hepatocellular carcinoma.

The prompt text is retained in Chinese because the source clinical records and radiology reports were written in Chinese. File names and repository documentation are version-neutral and publication-oriented. Prompt versions used in the manuscript should be identified by a frozen GitHub release or commit hash rather than by adding version numbers to file names.

## Repository contents

```text
prompts/
├── tumor_burden_response_assessment/
│   ├── direct_prompting_baseline.txt
│   ├── structured_reasoning_baseline.txt
│   └── full_rule_guided_prompt.txt
├── safety_assessment/
│   ├── treatment_timeline_identification_prompt.txt
│   ├── treatment_timeline_verification_prompt.txt
│   ├── symptom_adverse_event_assessment_prompt.txt
│   ├── laboratory_adverse_event_assessment_prompt.txt
│   ├── laboratory_adverse_event_verification_prompt.txt
│   ├── symptom_adverse_event_reflection_prompt.txt
│   ├── laboratory_adverse_event_reflection_prompt.txt
│   └── laboratory_toxicity_assessment_prompt.txt
└── treatment_suitability_assessment/
    └── treatment_suitability_assessment_prompt.txt
```

## 1. Tumor burden response assessment

Three prompting strategies are provided for the tumor burden response experiment:

| Strategy | File | Role in the study |
|---|---|---|
| Direct prompting | `prompts/tumor_burden_response_assessment/direct_prompting_baseline.txt` | Baseline that directly predicts DCR and ORR from paired reports |
| Structured reasoning | `prompts/tumor_burden_response_assessment/structured_reasoning_baseline.txt` | Baseline that performs lesion identification, lesion-response assessment, internal CR/PR/SD/PD integration, and DCR/ORR mapping without the auxiliary recognition and interpretation rules used by the full rule-guided prompt |
| Full rule-guided prompt | `prompts/tumor_burden_response_assessment/full_rule_guided_prompt.txt` | Primary prompt used for the reported ARTS-LLM tumor burden response workflow |

**Input:** paired pre- and post-treatment CT/MRI reports, with AFP values used only as optional supporting information.

**Full rule-guided prompt process:** lesion identification and longitudinal matching; target-lesion, non-target-lesion, and new-lesion assessment; internal mRECIST response integration; evidence-response consistency reflection; and deterministic mapping of the internal response to disease control rate (DCR) and objective response rate (ORR) endpoints.

**Full rule-guided prompt output:** structured lesion-level evidence, DCR status, ORR status, and supporting source text. The internal CR/PR/SD/PD state is used for reasoning and is not the final study endpoint.

**Model used in the primary workflow:** DeepSeek-V4-Flash.

## 2. Treatment tolerability assessment

Treatment tolerability assessment is implemented as a sequence of focused prompts rather than a single long prompt. It comprises treatment-related adverse-event assessment and laboratory toxicity assessment.

| Stage | Prompt | Function | Model in the study |
|---|---|---|---|
| 1 | `treatment_timeline_identification_prompt.txt` | Identify actually performed interventions, treatment type, and date | Qwen-8B |
| 2 | `treatment_timeline_verification_prompt.txt` | Recover missed treatments and reject planned, historical, or examination-only mentions | Qwen-8B |
| 3 | `symptom_adverse_event_assessment_prompt.txt` | Identify new or worsened clinical adverse events after treatment | DeepSeek-V4-Flash |
| 4 | `laboratory_adverse_event_assessment_prompt.txt` | Identify explicitly documented laboratory-related adverse events | DeepSeek-V4-Flash |
| 5 | `laboratory_adverse_event_verification_prompt.txt` | Verify laboratory-event evidence and remove unsupported candidates | DeepSeek-V4-Flash |
| 6 | `symptom_adverse_event_reflection_prompt.txt` | Check symptom-event, grade, and source-evidence consistency | DeepSeek-V4-Flash |
| 7 | `laboratory_adverse_event_reflection_prompt.txt` | Check laboratory-event, grade, and source-evidence consistency | DeepSeek-V4-Flash |
| 8 | `laboratory_toxicity_assessment_prompt.txt` | Compare pre/post laboratory tests across five functional safety domains | DeepSeek-V4-Flash |

CTCAE v6.0 criteria were used as an external retrieval resource for adverse-event terminology and grading. The official CTCAE resource is not redistributed in this repository. The laboratory toxicity prompt evaluates coagulation/bleeding, cholestasis/biliary abnormalities, renal/dehydration risk, infection/myelosuppression risk, and hepatic functional reserve based on ALBI.

## 3. Treatment suitability assessment

**File:** `prompts/treatment_suitability_assessment/treatment_suitability_assessment_prompt.txt`

**Input:** DCR/ORR results, clinical adverse events with CTCAE grades and evidence, and five-domain laboratory toxicity results.

**Process:** assign tumor-benefit grade `E` from DCR/ORR, clinical adverse-event tolerance `A` from the highest clinical CTCAE grade, and organ-function tolerance `T` primarily from the change in pre/post-treatment ALBI grade while retaining the five laboratory-toxicity domains as supporting tolerability evidence. The final treatment-tolerability grade is `S = min(A, T)`, after which the prespecified benefit-tolerability decision matrix is applied.

**Output:** one of three formal treatment-suitability classes: `Continue`, `Adjust`, or `Switch`. If the evidence is insufficient to determine the required benefit or tolerability level, no definitive treatment-suitability class is assigned and physician review is requested. This indeterminate state is not treated as a fourth treatment-suitability class. The output is decision support and does not replace physician judgment.

**Model used in the study:** DeepSeek-V4-Flash.

## Inference settings

- Patient records were processed in independent model sessions.
- Temperature was fixed at `0.1` in the reported experiments.
- Other generation parameters were left at the corresponding API defaults unless otherwise reported in the manuscript.
- Structured JSON output was required by the prompt contracts.

## Reproducibility and privacy

This repository contains prompts only. It intentionally excludes patient-level clinical data, model outputs, API credentials, environment files, and the CTCAE knowledge resource. The prompt files listed in `SHA256SUMS.txt` correspond to the frozen public release used for manuscript reporting.

## Citation

Please cite the accompanying manuscript and the archived repository release. Before first publication, replace the author placeholders in `CITATION.cff` and create a tagged GitHub release. Connecting the repository to Zenodo is recommended so the exact release receives a DOI.

## License

Unless otherwise stated, the original prompt text and repository documentation are released under the Creative Commons Attribution 4.0 International license. Third-party clinical standards and terminology resources are not included and remain subject to their respective terms.
