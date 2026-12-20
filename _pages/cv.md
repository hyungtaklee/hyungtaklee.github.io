---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<div class="cv-section" markdown="1">

*Ph.D. student specializing in sequential decision-making and preference learning*<br>
[Download my CV (PDF)]({{ base_path }}/files/Hyungtak_Lee_CV.pdf)

## Education

### Iowa State University <span class="cv-item-date">Aug. 2023 – Expected May 2029</span>
{: .cv-item-header }

Ph.D. in Computer Science, Ames, IA<br>
Advisor: Christopher J. Quinn · GPA: 3.96/4.0

### Kwangwoon University <span class="cv-item-date">Mar. 2017 – Feb. 2023</span>
{: .cv-item-header }

B.S. in Computer Engineering, Seoul, Korea<br>
GPA: 4.29/4.5 (3.81/4.0) · Dean's List (3 semesters)

## Research Experience

### Ph.D. Researcher <span class="cv-item-date">Aug. 2024 – Present</span>
{: .cv-item-header }

*Iowa State University*

* Developing Bayesian inference methods for **preferential Gaussian processes** to predict human choices and guide **preference-based Bayesian optimization**.
* Implemented and benchmarked inference methods in **PyTorch and GPyTorch**. In preliminary tests, our method estimated choice probabilities more accurately than a baseline while taking **about half as long**.

### Collaborative Project in LLM Fine-Tuning <span class="cv-item-date">Apr. 2026 – Dec. 2026</span>
{: .cv-item-header }

*Iowa State University*

* Designed an **uncertainty-guided method** for LoRA adapter placement with Prof. Mengdi Huai’s group. **Co-first author** of a [short paper](/publication/2026-01-01-uq-finetuning-llm) accepted at **ACM WSDM 2027**.
* Used **78–82% fewer trainable adapter parameters** while retaining **93.5–99.5%** of the accuracy of all-block LoRA across three reasoning benchmarks.

### Research Assistant <span class="cv-item-date">Jul. 2021 – Aug. 2023</span>
{: .cv-item-header }

*Computer Communications Lab, Kwangwoon University*

* Proposed a GAN that generated fire images with bounding-box labels for object detection. First author of the resulting [journal paper in *Sensors*](/publication/2023-01-01-robust-data-augmentation-gan) and co-inventor on the [registered Korean patent](/publication/2026-02-01-patent-gan-fire-augmentation).
* Contributed to government-funded projects on generative data augmentation and lightweight edge object detection.

## Publications & Patent
{: #publications-and-patent }

{% assign papers = site.publications | where_exp: "item", "item.category != 'patents'" | reverse %}
{% assign patents = site.publications | where: "category", "patents" | reverse %}
{% assign publications = papers | concat: patents %}
<ul class="cv-publications">
  {% for post in publications %}
    {% include archive-single-cv.html %}
  {% endfor %}
</ul>

## Teaching

{% for course in site.teaching reversed %}
{% assign term = course.date | date: "%b. %Y" %}
<h3 class="cv-item-header">
  <a href="{{ base_path }}{{ course.url }}">{{ course.title }}</a>
  <span class="cv-item-date">{{ course.cv_period | default: term }}</span>
</h3>
<p><em>{{ course.type | split: ',' | first }}, {{ course.venue | split: ',' | first }}</em></p>
<ul><li>{{ course.cv_summary | default: course.excerpt | strip_html }}</li></ul>
{% endfor %}

## Other Experience

### Korean Military Service (KATUSA) <span class="cv-item-date">Dec. 2019 – Jul. 2021</span>
{: .cv-item-header }

*Assigned to the Eighth U.S. Army*

* Served as a network specialist in a U.S. Army signal brigade and received the Army Commendation Medal.

## Technical Skills
{: #skills }

* **Methods:** Bayesian optimization, Gaussian processes, preference learning, Bayesian inference, statistical modeling, adaptive experimental design, multi-armed bandits, uncertainty quantification, human-in-the-loop optimization
* **Languages:** Python, C/C++, ARMv8 Assembly
* **Frameworks & Tools:** PyTorch, BoTorch, GPyTorch, NumPy, CUDA, Git, Linux, LaTeX

</div>
