# Augmenting Transformer Architecture with External Knowledge Sources for Enhanced Commonsense Reasoning

**Authors:** Zarin Tasnim, Kowsar Mahmud Pappu, **Afroza Parvin Disa**, Muhammad Masroor Ali  
**Affiliation:** Department of Computer Science & Engineering, Bangladesh University of Engineering & Technology (BUET), Dhaka, Bangladesh  
**Portfolio:** [Publication Overview](https://exotisa202.github.io/publications/disa2024commonsense/) · [Project Write-Up](https://exotisa202.github.io/projects/kear-commonsense-reasoning/)

![BUET CSE](https://img.shields.io/badge/BUET-CSE%20Thesis-0a132d)
![Model](https://img.shields.io/badge/Backbone-ELECTRA--base%20(110M)-103cc7)
![Dataset](https://img.shields.io/badge/Benchmark-CommonsenseQA-4a6fa5)
![Accuracy](https://img.shields.io/badge/CSQA%20Dev%20Acc-79.19%25-103cc7)

---

## Visual Preview

![KEAR External-Attention Pipeline and CommonsenseQA Accuracy Results](assets/kear-overview.png)

---

## Abstract

In order to attain high performance, modern AI systems rely heavily on large transformer architectures with enormous parameter counts and self-attention mechanisms. To incorporate world context and outside knowledge without scaling model size, this work investigates augmenting transformer encoders with an external attention mechanism—**Knowledgeable External Attention for Commonsense Reasoning (KEAR)**—coupled with an **ELECTRA-base (110M)** discriminator. By retrieving and concatenating structured, lexical, and training-set knowledge directly at the input level, the augmented model outperforms both the standalone ELECTRA-base baseline and a fine-tuned GPT-3 (175B) model on **CommonsenseQA**, while remaining updatable through external knowledge sources.

---

## Methodology

### Problem Formulation
Given a commonsense question $q$ and five candidate answer choices $\{c_1, \dots, c_5\}$, the model predicts a probability distribution $P$ over all choices and selects the highest-probability answer.

### External Knowledge Sources & Preprocessing
Rather than altering transformer layer internals, retrieved knowledge tokens $K$ are concatenated directly with the tokenized question-choice input $X$ using the BERT tokenizer:

$$H_0 = [X ; K] = [x_1, \dots, x_N, x_1^K, \dots, x_{N_k}^K]$$

Scaled dot-product attention ($\text{score}(h_t, x_i) = \frac{h_t^\top x_i}{\sqrt{d}}$) then reasons jointly across input text and retrieved knowledge:

1. **Knowledge Graph (ConceptNet 5.5):** Extracts English head/tail concept pairs, filters purposeful semantic relation types using edge confidence weights, and selects top-weighted subject–relation–object triples linking question and answer concepts.
2. **Dictionary (Wiktionary):** Retrieves the first lexically matched definition for key concepts appearing in questions and answer choices to supply semantic meaning regardless of word frequency.
3. **Training Data (CommonsenseQA):** Retrieves analogous Q&A pairs from the 12k-question CommonsenseQA training set as additional grounding context.

### Model & Training Setup
- **Backbone:** `ELECTRA-base` discriminator (110M parameters), pretrained via Replaced Token Detection (RTD).
- **Optimizer:** AdamW
- **Batch size:** ≤ 48 (fits on a single GPU)
- **Epochs:** 10 (best checkpoint selected on the development set)

---

## Retrieved Knowledge Examples

*Adapted from Tables I and II of the paper (correct answers in **bold**; both selected by KEAR).*

| Question | Choices | ConceptNet KG Triples | Wiktionary Definition | Retrieved Training Example |
| :--- | :--- | :--- | :--- | :--- |
| **What has a surface with many sides?** | **A) Tetrahedron**, B) Object, C) Bird, D) Lake, E) Triangle | `surface AtLocation {Tetrahedron}`<br>`surface AtLocation {Object}`<br>`surface AtLocation {Lake}` | **Surface:** Side/Face of an object<br>**Tetrahedron:** Object with four sides/faces | *What has 4 equal smooth surfaces?* → **Tetrahedron** |
| **What does a dog like?** | A) Salad, B) Petted, C) Affection, **D) Bone**, E) Cricket | `dog Desires {Petted}`<br>`dog Desires {Affection}`<br>`dog Desires {Bone}` | **Dog:** A mammal, pet of humans<br>**Bone:** A rigid organ, constitutes skeletons | *What do dogs like to eat?* → **Bone** |

---

## Results (CommonsenseQA Dev Set)

| Model | Parameters | External Knowledge | Accuracy (%) |
| :--- | :---: | :---: | :---: |
| Fine-tuned GPT-3 *(cited in paper)* | 175B | — | 73.00% |
| ELECTRA-base (baseline) | 110M | None | 75.00% |
| **ELECTRA-base + KEAR (ours)** | **110M** | **ConceptNet + Wiktionary + CSQA** | **79.19%** |

> Adding KEAR lifts **ELECTRA-base (110M)** accuracy from **75.00% to 79.19%** (**+4.19 percentage points**) with **zero additional model parameters**, surpassing fine-tuned **GPT-3 (175B)** on a single GPU.

---

## Error Analysis & Future Directions

**Key failure modes observed:**
- **Ambiguous questions** open to multiple valid interpretations.
- **Knowledge-source coverage gaps** where ConceptNet or Wiktionary miss nuanced contexts.
- **Dataset & codebase currency** (e.g., unavailability of updated larger datasets such as MNLI during experimentation).

**Future work:**
- Extending KEAR to additional NLP tasks beyond multiple-choice QA.
- Ensembling diverse external-attention backbones.
- Enriching and updating underlying knowledge graphs and dictionaries.
- Exploring multi-backbone external-attention architectures for multilingual tasks and translation.

---

## Citation

```bibtex
@misc{tasnim2024kear,
  title  = {Augmenting Transformer Architecture with External Knowledge Sources for Enhanced Commonsense Reasoning},
  author = {Tasnim, Zarin and Pappu, Kowsar Mahmud and Disa, Afroza Parvin and Ali, Muhammad Masroor},
  year   = {2024},
  note   = {Department of Computer Science and Engineering, Bangladesh University of Engineering and Technology (BUET)}
}
```
