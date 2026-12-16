---
layout: single
title: "Curriculum Vitae (plain version)"
permalink: /cv-markdown/
author_profile: false
classes: wide
---

{% assign cv = site.data.cv %}
*Last updated: {{ cv.basics.lastUpdated }}*

# Ian Zhang
*Curriculum Vitae*

My downloadable CV can be found <a href="{{ cv.basics.pdf | relative_url }}" target="_blank" rel="noopener">here</a>.

## Contact Information

- **Email:** [ianz.zhang@mail.utoronto.ca](mailto:ianz.zhang@mail.utoronto.ca)
- **Website:** [ian-zhang.com](https://ian-zhang.com)
- **Google Scholar:** [scholar.google.ca/citations?user=0FL5fjMAAAAJ](https://scholar.google.ca/citations?user=0FL5fjMAAAAJ&hl=en)
- **ORCiD:** 0009-0003-0066-6865

## Education

**PhD in Statistics**, University of Toronto — *Sep 2026 – Present*
- Advisors: Joshua Speagle, Thibault Randrianarisoa

**MSc in Statistics**, University of Toronto — *Sep 2025 – Jun 2026*
- Advisor: Nancy Reid

**Honours BSc in Statistics & Mathematics**, University of Toronto — *Sep 2021 – Jun 2025*
- Advisor: Jun Young Park
- Graduated with high distinction

## Publications and Preprints

<sup>†</sup>: Corresponding Author &nbsp;&nbsp; \*: Equal contribution

### PUBLISHED

Michael A. Kouritzin, **Ian Zhang**<sup>†</sup>, Jyoti Bhadana, Seoyeon Park. Markov Processes for Enhanced Deepfake Generation and Detection. *AIMS Mathematics*, 2026, 11(4): 11731–11759. [doi: 10.3934/math.2026483](https://doi.org/10.3934/math.2026483)

### UNDER REVIEW

Aditya Khan, **Ian Zhang** (2026).<br>
*Parametric Hotspot Analysis with the Getis-Ord Statistic.*


### PREPRINTS

**Ian Zhang**<sup>†</sup>, Thibault Randrianarisoa (2026).<br>
   *The Impact of Likelihood Tempering on the Limiting Predictive Moments of Variational Bayesian Linear Neural Networks.*<br>
   [arXiv: 2610.09132](https://arxiv.org/abs/2610.09132)

Gabriel Liu<sup>\*</sup>, **Ian Zhang**<sup>\*,†</sup>, . . ., Arnav Nambiar, . . ., Daniel Alessi (2026).<br>
   *LiBRE: Statistical Learning for Representative Brine Design and Lithium Enrichment Analysis.*<br>
   [EarthArXiv: 16730](https://eartharxiv.org/repository/view/16730/)

### IN PROGRESS

Hanlong Chen<sup>\*</sup>, **Ian Zhang**<sup>\*</sup>, . . . , Malcolm Binns (2026).<br>
   *Assessment Age and Cognitive Heterogeneity Beyond Severity and Age Subtype Labels in Memory-Clinic Dementia.*

**Ian Zhang**<sup>†</sup>, Finn Tran, Meredith Franklin (2026).<br>
   *Spatial Dependence Regularization for Improved Generalization in Climate Downscaling Models.*

**Ian Zhang**<sup>\*</sup>, Noah Ripstein<sup>\*</sup> (2026).<br>
   *Discontinuities in Optimal Variational Approximations under Varying Orders of Rényi Divergence.*

## Research Experience

**Graduate Research Assistant**, Baycrest Institute/University of Toronto — *2025 – Present*<br>
Supervisor: Malcolm Binns

**Summer Research Trainee**, McGill University — *2025*<br>
Supervisor: Jianguo (Jeff) Xia

**Research Assistant**, University of Alberta — *2023 – 2024*<br>
Supervisor: Mike Kouritzin

## Teaching

{% for group in cv.teaching %}
{% ifchanged %}### {{ group.role }}{% endifchanged %}

{% if group.academicYear %}#### {{ group.academicYear }}{% endif %}

{% for item in group.items -%}
- {{ item.course }} — *{{ item.date }}*
{% endfor %}
{% endfor %}

## Presentations

### CONFERENCE TALKS

**2026 SSC Annual Meeting in Hamilton** — *2026*<br>
Presented *Likelihood Tempering to Mitigate Prior Dominance in Variational Posteriors for Bayesian Neural Networks* in the New Frontiers in Bayesian Analysis session.

**2025 SSC Annual Meeting in Saskatoon** — *2025*<br>
Presented *Markov Processes for Enhanced Deepfake Generation and Detection* in the Probability session.

**Third Joint SIAM/CAIMS Annual Meetings** — *2025*<br>
Presented *Markov Processes for Enhanced Deepfake Generation and Detection* in the Machine Learning and Stochastic Processes session.

### POSTERS

**DSI Talent Showcase** — *2027*<br>
Will present *The Impact of Likelihood Tempering on the Limiting Predictive Moments of Variational Bayesian Linear Neural Networks.*

**The Thirteenth Annual Canadian Statistics Student Conference** — *2025*<br>
Presented *Comparing Exact and Approximate Inference for Spatial Autocorrelation Tests: A Power Analysis.*

## Honours and Awards

**Anna & Alex Beverly Memorial Fellowship** — *2025*<br>
Awarded by University College (University of Toronto) for general proficiency during my undergraduate degree.

**NSERC Undergraduate Student Research Award (x2)** — *2023, 2024*<br>
Awarded by the University of Alberta to research Markov process methods for deepfake generation and detection.

**Jack Zwaigenbaum Scholarship** — *2022*<br>
Awarded by University College (University of Toronto) for academic excellence in my first year of undergraduate studies.

**Dean's List Scholar (x4)** — *2022, 2023, 2024, 2025*<br>
Awarded by the Faculty of Arts and Science (University of Toronto) for maintaining academic excellence every year of my undergraduate degree.

## Grants

**CSSC Travel Grant** — *2025*<br>
Awarded to full-time Canadian students presenting a poster or giving a talk at the Canadian Statistics Student Conference.

## Services

{% for group in cv.services %}
### {{ group.category }}

{% for item in group.items %}
**{{ item.title }}** — *{{ item.date }}*{% if item.description %}<br>
{{ item.description }}{% endif %}

{% endfor %}
{% endfor %}

## Other

- **Citizenship:** Canadian
- **Languages Spoken:** English (native), Mandarin (native), Japanese (intermediate)
- **Memberships:** Statistical Society of Canada
