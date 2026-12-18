---
layout: post
title: "Paper Review on Emotion Representations in Large Language Models"
date: 2026-04-27 10:30:00
description: A review of emotion representations, activation steering, and their influence on LLM behavior.
tags: paper-review
categories: paper-review
---

**Review of [Emotion Concepts and their Function in a Large Language Model](https://arxiv.org/abs/2604.07729)** by Sofroniew et al., Anthropic.

---

### 1. Emotion Representations in LLMs

This work investigates how **Claude Sonnet 4.5** internally represents emotion concepts and how these representations influence its behavior. The authors introduce the concept of **functional emotions**, distinguishing emotion-related model behavior from subjective emotional experiences.

---

### 2. Extracting and Analyzing Emotion Vectors

The authors extract activation vectors for **171 emotion concepts** using synthetic stories, contrastive subtraction, and PCA-based denoising. Their analysis reveals a structured representation space organized around **valence and arousal**, similar to psychological models of human emotions.

---

### 3. Activation Steering and Model Behavior

The study demonstrates that emotion representations influence not only the tone of generated responses but also model preferences and alignment-related behaviors, including **sycophancy** and **reward hacking**.

---

### My Notes

I presented this paper at **CCDS, IUB**, on April 27, 2026. I was particularly interested in how emotion representations emerge across model layers and whether these representations generalize across different contexts.

I later explored cross-lingual emotion representations and steering in our work on [Emotion Activation Steering Across Languages](https://arxiv.org/abs/2612.14333).

### Presentation Slides

[Open the presentation in Google Slides](https://docs.google.com/presentation/d/e/2PACX-1vQuhnoXvD2LWrqp0cYsCZ1IjLkitBnCPt7U8_7wf62cBxWQ7_ev5_flNFqsbx9mc3kxAltHIKdqTq8r/pub?start=false&loop=false&delayms=3000)

<iframe
  title="Emotion Representations in Large Language Models — CCDS presentation"
  src="https://docs.google.com/presentation/d/e/2PACX-1vQuhnoXvD2LWrqp0cYsCZ1IjLkitBnCPt7U8_7wf62cBxWQ7_ev5_flNFqsbx9mc3kxAltHIKdqTq8r/pubembed?start=false&amp;loop=false&amp;delayms=3000"
  class="rounded z-depth-1"
  style="display: block; width: 100%; height: auto; aspect-ratio: 960 / 569; border: 0;"
  loading="lazy"
  allowfullscreen>
</iframe>
