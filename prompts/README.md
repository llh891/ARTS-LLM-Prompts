# ARTS-LLM Prompts

English-language prompt set corresponding to the ARTS-LLM workflow for tumor burden response assessment, treatment tolerability assessment, and generation of an Interpretable Integrated Assessment Report in patients receiving interventional treatment for hepatocellular carcinoma.

The prompt logic, evidence boundaries, quantification rules, and structured output contracts are preserved from the study workflow. The public prompts are provided in English for an international readership. Prompt sets cited in the manuscript should be identified by a frozen GitHub release or commit hash rather than by version numbers in individual file names.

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
└── integrated_assessment_report/
    └── interpretable_integrated_assessment_report_prompt.txt
```

## 1. Tumor burden response assessment

Three prompting strategies are provided:

| Strategy | File | Role in the study |
|---|---|---|
| Direct prompting | `prompts/tumor_burden_response_assessment/direct_prompting_baseline.txt` | Baseline that directly predicts DCR and ORR from paired reports |
| Structured reasoning | `prompts/tumor_burden_response_assessment/structured_reasoning_baseline.txt` | Baseline that performs lesion identification, lesion-response assessment, internal CR/PR/SD/PD integration, and DCR/ORR mapping without the detailed auxiliary rules |
| Full rule-guided prompt | `prompts/tumor_burden_response_assessment/full_rule_guided_prompt.txt` | Primary prompt for the reported tumor burden response workflow |

**Input:** paired pre-treatment and post-treatment CT/MRI reports, with AFP used only as optional supporting information.

**Full rule-guided process:** lesion identification and longitudinal matching; target-lesion, non-target-lesion, and new-lesion assessment; internal mRECIST response integration; evidence-response consistency reflection; and deterministic mapping to disease control rate (DCR) and objective response rate (ORR) endpoints.

**Output:** structured lesion-level evidence, DCR status, ORR status, and supporting source text. The internal CR/PR/SD/PD state is used only for reasoning and is not the final study endpoint.

**Primary model:** DeepSeek-V4-Flash.

## 2. Treatment tolerability assessment

Treatment tolerability is implemented as a sequence of focused prompts covering treatment-related adverse events and laboratory toxicity.

| Stage | Prompt | Function | Model in the study |
|---|---|---|---|
| 1 | `treatment_timeline_identification_prompt.txt` | Identify completed interventions, treatment type, and date | Qwen-8B |
| 2 | `treatment_timeline_verification_prompt.txt` | Recover missed treatments and reject planned, historical, or examination-only mentions | Qwen-8B |
| 3 | `symptom_adverse_event_assessment_prompt.txt` | Identify newly developed clinical adverse events after treatment | DeepSeek-V4-Flash |
| 4 | `laboratory_adverse_event_assessment_prompt.txt` | Identify explicitly documented laboratory-related adverse events | DeepSeek-V4-Flash |
| 5 | `laboratory_adverse_event_verification_prompt.txt` | Recover supported laboratory events missed initially | DeepSeek-V4-Flash |
| 6 | `symptom_adverse_event_reflection_prompt.txt` | Check symptom-event, grade, and source-evidence consistency | DeepSeek-V4-Flash |
| 7 | `laboratory_adverse_event_reflection_prompt.txt` | Check laboratory-event, grade, and source-evidence consistency | DeepSeek-V4-Flash |
| 8 | `laboratory_toxicity_assessment_prompt.txt` | Compare pre/post laboratory tests across five functional safety domains | DeepSeek-V4-Flash |

CTCAE v6.0 criteria were used as an external retrieval resource for adverse-event terminology and grading. The official CTCAE resource is not redistributed. The laboratory toxicity prompt evaluates coagulation/bleeding, cholestasis/biliary abnormalities, renal dysfunction/dehydration, infection/myelosuppression, and ALBI-related hepatic functional reserve.

## 3. Interpretable Integrated Assessment Report

**File:** `prompts/integrated_assessment_report/interpretable_integrated_assessment_report_prompt.txt`

**Input:** DCR/ORR results, clinical adverse events with CTCAE grades and evidence, and five-domain laboratory toxicity results.

**Process:** assign tumor-benefit grade `E` from DCR/ORR, adverse-event tolerance grade `A` from the highest clinical CTCAE grade, and organ-function tolerance grade `T` primarily from the pre/post ALBI-grade change while retaining the five laboratory toxicity domains as supporting evidence. Overall treatment tolerability is `S = min(A, T)`. The fixed E-by-S matrix then generates an interpretable integrated classification.

**Formal classifications:**
- `Favorable`: tumor benefit is present and overall tolerability is S2.
- `Intermediate`: tumor benefit is present and overall tolerability is S1.
- `Unfavorable`: disease control was not achieved (E0) or overall tolerability is S0.

If the evidence is insufficient to determine a required benefit or tolerability level, the result is `Indeterminate` and physician review is requested. Indeterminate is not a fourth formal classification.

**Model:** DeepSeek-V4-Flash.

## Inference settings

- Patient records were processed in independent model sessions.
- Temperature was fixed at `0.1` in the reported experiments.
- Other generation parameters were left at the corresponding API defaults unless otherwise reported in the manuscript.
- Structured JSON output was required by the prompt contracts.

## Reproducibility and privacy

This repository contains prompts only. It intentionally excludes patient-level clinical data, model outputs, API credentials, environment files, and the CTCAE knowledge resource. The files listed in `SHA256SUMS.txt` correspond to the frozen public release.

## Citation

Please cite the accompanying manuscript and the archived repository release. Connecting the repository to Zenodo is recommended so the exact release receives a DOI.

## License

Unless otherwise stated, the original prompt content and repository documentation are released under the Creative Commons Attribution 4.0 International license. Third-party clinical standards and terminology resources are not included and remain subject to their respective terms.
