---
layout: post
title: "Paper Review on J-Lens and Global Workspace in Language Models"
date: 2026-08-24 10:30:00
description: A review of the Jacobian Lens, verbalizable representations, internal reasoning, and their implications for AI alignment.
tags: paper-review
categories: paper-review
---

**Review of [Verbalizable Representations Form a Global Workspace in Language Models](https://arxiv.org/abs/2607.15495)** by Gurnee et al., Anthropic.

---

### 1. Jacobian Lens and J-Space

This work introduces the **Jacobian Lens** to identify internal representations associated with concepts that a language model could express. The authors construct a sparse representation of model activations using J-Lens vectors, referring to these components as the **J-space**.

---

### 2. Global Workspace and Internal Reasoning

The authors provide evidence that J-space representations support **intermediate reasoning, verbal reporting, and flexible computation**. Their experiments suggest that disrupting these representations impairs certain reasoning capabilities while leaving much of routine language processing intact.

---

### 3. Alignment Auditing and Reflection Training

The study explores how the J-Lens can reveal internal representations associated with evaluation awareness and potentially misaligned behavior. It also introduces **Counterfactual Reflection Training**, which encourages ethical reasoning through training on hypothetical reflections.

---

### My Notes

I presented this paper at **CCDS, IUB**, on August 24, 2026. I was particularly interested in how internal representations can reveal information that is not explicitly expressed in a model's output, and how interventions on these representations can help explain model behavior.

The findings provide a useful direction for mechanistic interpretability and alignment research, without necessarily implying subjective consciousness in language models.

For a comparison of how the three methods interpret intermediate activations, see my [research notes on the Logit Lens, Tuned Lens, and J-Lens]({% post_url 2026-07-12-lenses %}).

### References

- [Original Research Article](https://transformer-circuits.pub/2026/workspace/index.html)
- [arXiv Paper](https://arxiv.org/abs/2607.15495)

### Presentation Slides

[Open the presentation in Google Slides](https://docs.google.com/presentation/d/e/2PACX-1vRsmofk0hl99RoCFORt0qXgv70JFijKxKohlLReEK9m16Iq64zQ5srHlqaA3jLUTD-jApP9T7Vro5wM/pub?start=false&loop=false&delayms=3000)

<iframe
  title="Paper Review on J-Lens and Global Workspace in Language Models — CCDS presentation"
  src="https://docs.google.com/presentation/d/e/2PACX-1vRsmofk0hl99RoCFORt0qXgv70JFijKxKohlLReEK9m16Iq64zQ5srHlqaA3jLUTD-jApP9T7Vro5wM/pubembed?start=false&amp;loop=false&amp;delayms=3000"
  class="rounded z-depth-1"
  style="display: block; width: 100%; height: auto; aspect-ratio: 960 / 569; border: 0;"
  loading="lazy"
  allowfullscreen>
</iframe>
