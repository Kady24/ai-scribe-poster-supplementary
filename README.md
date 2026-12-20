# AI clinical scribes: can NLP write the note? Supplementary material

Supplementary material for the group poster *AI clinical scribes: can NLP write the note?* (PG Cert, AI in Medicine, Module 2, AIMed-26S-Mod2).

The poster has two parts: a literature review of AI scribes and natural language processing (NLP) for clinical documentation, and a small exploratory test. This repository holds the exploratory test.

**All data are fictional. No patient information was used.**

## The exploratory test in brief

- One group member wrote a fictional primary-care consultation transcript (chest pain on exertion) covering history, red-flag symptoms and a management plan.
- ChatGPT (GPT-6.1 Sol), a general-purpose LLM, was prompted once, with no revisions, to produce a concise structured note from the **written transcript only**.
- The unedited AI note was compared with a clinician-written note against a 29-item checklist.
- This tests text-to-note generation only. It does not test speech recognition, speaker identification, background noise, accents, real-time use or EHR integration.
- The clinician-note author scored both notes, so this was not an independent, blinded comparison.

## Files

| File | Contents |
|---|---|
| `01_transcript.md` | The fictional consultation transcript |
| `02_prompt.md` | The exact prompt, model and date |
| `03_ai_generated_note.md` | The unedited ChatGPT note |
| `04_clinician_note.md` | The clinician-written note |
| `05_checklist.md` | The 29 essential facts used for scoring |
| `06_scoring_framework.md` | Scoring definitions and limitations |
| `07_results.md` | Scores, times and example differences |

## How the fictional case was developed

The case is a fictional 54-year-old man with exertional chest pressure, cardiovascular risk factors and a plan for urgent assessment. It was written to include a clear history, relevant negatives, medication and allergy details, risk factors and a safety-netting plan, so that completeness could be checked against a fixed list of facts. The 29-item checklist was written from the transcript.

## AI use

ChatGPT (GPT-6.1 Sol) generated the test note. Claude (Anthropic) was used to help edit the poster text and for poster layout and formatting.
