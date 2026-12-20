---
title: "Monte Carlo Dropout-Based Fine-Tuning for LLMs"
collection: publications
category: conferences
permalink: /publication/2026-01-01-uq-finetuning-llm
excerpt: 'We used uncertainty estimates to choose which transformer blocks to fine-tune, reducing the number of trainable adapter parameters by 78–82% compared with applying LoRA to every block.'
date: 2026-12-20
venue: 'ACM WSDM 2027'
status: 'Accepted as a short paper at ACM WSDM 2027'
citation: 'Minoo Hong<sup>*</sup>, <b>Hyungtak Lee</b><sup>*</sup>, et al. &quot;Monte Carlo Dropout-Based Fine-Tuning for LLMs.&quot; <i>ACM WSDM 2027</i>, Short Paper (accepted). (<sup>*</sup>Equal contribution)'
---

Which transformer blocks should we fine-tune when we can train only a small number of adapters? We used Monte Carlo dropout to estimate uncertainty in each block and select where to place LoRA adapters.

Across GSM8K, HellaSwag, and WinoGrande, this approach used **78–82% fewer trainable adapter parameters** and retained **93.5–99.5% of the accuracy** achieved by applying LoRA to every block. On HellaSwag, for example, Qwen3-4B-Base reached 88.07% accuracy with selected blocks and 88.50% with all blocks.
