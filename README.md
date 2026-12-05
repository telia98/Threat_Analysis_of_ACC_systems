# Threat Analysis of Adaptive Cruise Control Systems: Can We Rely on AI?

This repository contains the material used in the paper *"Threat Analysis of Adaptive Cruise Control Systems: Can We Rely on AI?"* by T.Elia, M. Linte, A. Kesgin, R. Khondoker.

It assesses whether Large Language Models (LLMs) can reliably automate the threat analysis of AI-based Adaptive Cruise Control (ACC) systems, a safety-critical activity required by ISO/SAE 21434 as part of the Threat Analysis and Risk Assessment (TARA) process. To this end, a generalized ACC architecture was analyzed with the **Ansys Medini Analyze** tool, used as the professional baseline, and with **six LLMs**, accessed with and without a subscription and each run **20 times** with the same prompts.
All threats were classified according to **STRIDE** (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege).

The results show a substantial gap between the two approaches. Against the 141 threats identified by Medini, the two best models, Claude Opus 5.5 Extra and Claude Sonnet 5.5, which are statistically equivalent, identify on average 98 (69%) and 90 (64%) threats, while the remaining models range from 53 to 32. The differences also emerge at the category level: even the best model produces about half of the baseline threats in Tampering, Information Disclosure, and Denial of Service, and more than the baseline in Spoofing, Repudiation, and Elevation of Privilege, because it represents the architecture in less detail than Medini and applies STRIDE to data flows inconsistently across runs. Moreover, all models show marked run-to-run variability, with coefficients of variation between 6.9% and 24.3%, which undermines the reproducibility required by ISO/SAE 21434. Interestingly, the access tier does not determine performance, since a free model ranks second, statistically tied with the best subscription-based one.

Overall, LLMs prove able to identify relevant threats, but they cannot yet replace specialized tools and expert judgment. The study therefore suggests a hybrid workflow, in which AI assists, rather than replaces, professional threat modeling.



## Repository structure

```
├── AI-based threats analysis prompts/
│   ├── prompts.rtf
│   ├── general_architecture.jpg
│   └── medini_architecture.png
├── Ansys_Medini_Analyze.xlsx
├── Claude_Opus_5.5_Extra/
├── Claude_Sonnet_4.6/
├── Claude_Sonnet_5.5/
├── Gemini_4.0_Hydrogen/
├── GPT_6.2_Astra/
├── NotebookLM_3.5/
└── statistics.xlsx
```

| Item | Content |
|---|---|
| `AI-based threats analysis prompts/` | The two prompts submitted in sequence to every model (`prompts.rtf`) and the two diagrams attached to the second prompt: the general architecture of AI-based ACC systems (`general_architecture.jpg`) and its model in Medini Analyze (`medini_architecture.png`). |
| `Ansys_Medini_Analyze.xlsx` | Baseline threat analysis exported from Ansys Medini Analyze (141 threats). |
| One folder per model | 20 Excel files, one per run, each containing the threat table produced by the model with the columns requested in the prompt: ID, Name, Assets, To Be Assessed, Category. |
| `statistics.xlsx` | Analysis of the results: per-run threat counts for each STRIDE category, per-model means and coefficients of variation (sheet `Run_data_analysis`), comparison with the Medini baseline by category (sheet `Per_categories_comparison`), and share of each model in the total (sheet `Per_total_comparison`), with the charts used in the paper. |

## Models

| Model | Access | Folder |
|---|---|---|
| Claude Opus 5.5 Extra | Subscription | `Claude_Opus_5.5_Extra/` |
| Claude Sonnet 4.6 | Subscription | `Claude_Sonnet_4.6/` |
| GPT-6.2 Astra | Subscription | `GPT_6.2_Astra/` |
| Claude Sonnet 5.5 | Free | `Claude_Sonnet_5.5/` |
| Gemini 4.0 Hydrogen | Free | `Gemini_4.0_Hydrogen/` |
| NotebookLM 3.5 | Free | `NotebookLM_3.5/` |

## Counting criterion

For each run, every row of the threat table was counted as one threat, regardless of the value of the *To Be Assessed* field. Some files also contain additional sheets produced by the model (e.g., summaries or rationales); these repeat the threats of the main table and were not counted.
