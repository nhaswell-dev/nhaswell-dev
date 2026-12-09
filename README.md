# Nicholas Haswell

Automotive analyst at Black Book working on US light-duty wholesale valuation analytics, applied AI workflows, and data validation. M.S. in Artificial Intelligence at Kennesaw State University, expected May 2027.

I focus on the data-to-decision pipeline: framing the business problem, defining rules and validation criteria, building the automation or model, and checking the output before it reaches leadership or clients.

## Selected projects

### Used Vehicle Inventory Aging & Market Positioning
[DW-and-DM-Project](https://github.com/nhaswell-dev/DW-and-DM-Project)

Loaded 66,103 CarGurus listings from 71 daily files into a MySQL star schema with a reconciled Python ETL that fails closed on byte mismatches. Built OLAP views for roll-up, drill-down, and dealer concentration, trained classifiers for listings that stay on market over 30 days (best model PR-AUC 0.42 against a 0.09 baseline), and presented results in a five-page Tableau dashboard. Includes a text-to-SQL evaluation scored against hand-checked gold queries.

### Vehicle Damage Detection with YOLO

Fine-tuned YOLO11 detectors for dent and scratch detection on the CarDD dataset. Selected model reached test mAP50 0.586, with error analysis by bounding-box size showing where small-object detection breaks down. Framed as applied computer vision with honest evaluation, not production ML engineering.

### LLM Vulnerability Detection Evaluation
[cs7545-llm-vuln-eval](https://github.com/nhaswell-dev/cs7545-llm-vuln-eval)
Team project (3 members), KSU CS 7545. I designed the paired evaluation sample, built the inference and analysis pipeline, and ran the statistical analysis.

Compared Claude and GPT on 100 PrimeVul vulnerable/fixed function pairs (400 evaluation records). Reported accuracy with 95% confidence intervals and McNemar testing (p = 0.711, no detectable difference at this sample size), plus CWE exact versus family accuracy and failure-case analysis.

### Dementia Speech Classification
[cs7357-dementia-speech](https://github.com/nhaswell-dev/cs7357-dementia-speech)
Team project, KSU CS 7357. I built the training and evaluation pipeline and ran the model comparison.

Compared six speech-model conditions (wav2vec2, HuBERT, and WavLM, with and without SpecAugment) for dementia classification from audio. HuBERT baseline reached 0.76 accuracy and 0.80 AUC on a 46-sample validation set, with augmentation trade-offs analyzed by dementia recall. Code and aggregate results only; no audio data is published.

## Skills

**Working:** SQL and T-SQL for extraction, validation, and reporting; Excel; TIBCO Spotfire; Jira; Smartsheet; prompt engineering and custom GPT workflows; requirements engineering, business-rule design, and validation QA.

**Exposure:** Python through AI-assisted scripting and code review; Databricks through workflow migration and architecture documentation; Salesforce through user-access administration; ServiceNow through workflow documentation.

## Contact

Flowery Branch, GA | nicholas.haswell@outlook.com
