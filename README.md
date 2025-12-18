# Psychosomatic Triage from EMRs  
### An Interpretable NLP Framework for Clinical Decision Support

## Overview
This project implements an interpretable NLP system to identify **psychosomatic-leaning patient encounters** from electronic medical records (EMRs).  
It is designed as an **assistive triage tool**, not a diagnostic system, helping surface cases with medically unexplained or psychosomatic symptom patterns.

The system assigns a **Psychosomatic Load (PSL) score (1–5)** and extracts clinically meaningful rationales from discharge summaries.

---

## Problem Motivation
Patients with psychosomatic symptoms often undergo repeated tests with normal results, leading to resource overuse and delayed psychological care.  
Currently, no automated system exists to flag such cases early from routine EMR text.

This project explores whether **textual + structured clinical signals** can be combined to improve psychosomatic triage.

---

## Key Features
- Interpretable PSL scoring (1–5 scale)
- Rationale and key phrase extraction
- Combines unstructured clinical text with structured trajectory features
- Clinician-validated labeling with LLM-assisted weak supervision
- Designed as a **supportive, informational tool** (not diagnostic)

---

## Dataset
- **Source:** MIMIC-IV (de-identified clinical dataset)
- **Gold Set:** 300 discharge summaries labeled by two clinical experts  
- **Silver Set:** ~2,500 summaries weakly labeled using GPT with expert-validated prompts
- High inter-annotator agreement (QWK ≈ 0.84)

---

## Methodology
The final model is an ensemble combining:
- Fine-tuned **ClinicalBERT** (sliding-window inference)
- **TF-IDF + Linear SVM**
- **TF-IDF + ElasticNet**

Structured features include:
- Repeated normal test frequency
- Referral density
- Negation and psychosocial language cues

---

## Results
- Improved calibration and classification over text-only baselines
- Strong alignment with clinician judgment
- Generated rationales perceived as clinically meaningful in evaluation

---

## Tech Stack
- **Language:** Python  
- **NLP Models:** ClinicalBERT  
- **ML:** scikit-learn, PyTorch  
- **Data:** MIMIC-IV  
- **Labeling:** GPT-assisted weak supervision  

---

## Disclaimer
This system is **not a medical decision-maker** and must not be used for diagnosis or treatment.  
It is intended solely as an assistive and educational tool. Always consult a qualified clinician.

---

## Contributors
- Dataset EDA & Model Implementation  
- Interviews, Storyboarding, and Persona Design  
- Literature Review and Problem Formulation  

---

## References
- MIMIC-IV Clinical Database  
- JMIR Med Inform (2025)  
- BMJ Open (2021)  
- Frontiers in Psychiatry (2010)
