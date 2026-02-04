# Agentic Self-Refinement for German–English Machine Translation

This project proposes an **agentic, multi-model machine translation system** that reconciles the trade-off between **fluency** and **faithfulness** in modern translation systems. By orchestrating large language models (LLMs) and classical neural machine translation (NMT) models into specialized roles, the system achieves higher semantic accuracy while significantly reducing hallucinations.

## Project Motivation
Large Language Models such as **Llama-3** and **Gemini** generate fluent translations but are prone to hallucinations and semantic drift. In contrast, classical NMT models like **OPUS-MT** are reliable and faithful but often rigid and stylistically limited.

This project addresses the central challenge:

> **Fluency vs. Safety is not a trade-off — it is a coordination problem.**

## Core Idea: Agentic MT Triad Architecture
We introduce a **three-agent translation pipeline**, where each model performs a distinct, non-overlapping role:

1. **Drafter (Llama-3)**  
   Generates an initial fluent English translation from German input.

2. **Refiner (Gemini 1.5 Flash)**  
   Compares the source sentence and draft translation to correct semantic errors, omissions, and hallucinations while preserving fluency.

3. **Auditor (OPUS-MT)**  
   Back-translates the refined output into German and verifies semantic consistency using **BERTScore**.

If semantic drift is detected (BERTScore < τ), the refined output is rejected and the system falls back to a safer alternative.

## Methodology
- Source language: German  
- Target language: English  
- Dataset: WMT14 DE→EN  
- Drift threshold: τ = 0.85  
- Evaluation metrics:
  - **BLEU** (lexical overlap)
  - **COMET** (semantic adequacy)
  - **BERTScore** (semantic consistency)
  - Drift rate

## Key Results
| Metric | Baseline (Llama-3) | Agentic System | Improvement |
|------|--------------------|---------------|-------------|
| BLEU | 28.4 | 29.1 | +0.7 |
| BERTScore | 0.89 | 0.94 | +0.05 |
| Drift Rate | 12% | 2% | −10% |

### Insights
- OPUS-MT scores higher on BLEU (literal accuracy)
- Gemini scores higher on COMET (semantic meaning)
- The agentic pipeline **combines both strengths**
- Hallucinations are reduced by **~10%**

## Qualitative Analysis
- Improved medical terminology and domain-sensitive translations
- Effective detection and rejection of hallucinated meanings
- Better handling of complex linguistic structures compared to standalone NMT

## Technologies Used
- Python
- Llama-3 (Drafter)
- Gemini 1.5 Flash (Refiner)
- OPUS-MT (Auditor)
- Hugging Face
- BERTScore
- BLEU / COMET evaluation metrics

## Limitations
- API rate limits for Gemini slow refinement cycles
- Back-translation is imperfect
- Static drift threshold may not generalize across all domains
- No document-level context (sentence-level only)

## Authors
- **Alina Hasan**
- Adarsh Prabhudesai
- Sai Dinesh

## Course
EN.601.668 – Machine Translation  
Johns Hopkins University
