---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download my CV as a PDF](/files/skianis_konstantinos_cv_eng.pdf){: .btn .btn--info}
{% if site.author.googlescholar %}[Google Scholar profile]({{ site.author.googlescholar }}){: .btn .btn--info}{% endif %}

Education
======
* Ph.D. in Computer Science, École Polytechnique, France, 2015-2019  
  Thesis: ["Novel Representations, Regularization & Distances for Text Classification"](/files/PhD_thesis_SKIANIS.pdf), DaSciM team (LIX), advisor: Prof. Michalis Vazirgiannis
* M.Sc. in Mathematics, Vision and Learning ([MVA](https://www.master-mva.com/)), École Normale Supérieure Paris-Saclay (Cachan), France, 2014-2015
* B.Sc. in Computer Science (4-year curriculum), Athens University of Economics and Business, Greece, 2013

Positions
======
* Assistant Professor of Natural Language Processing with Artificial Intelligence, Department of Computer Science and Engineering, University of Ioannina, Greece
* Founder, [BLUAI](http://bluai.github.io/), a Greek AI company accelerating AI adoption and incorporating novel NLP technologies
* Co-founder, [Primehost](https://primehost.ai/), an AI startup for short-term rentals, 2023-2026 (successful exit: [acquired by Hosthub](https://www.hosthub.com/blog/hosthub-acquires-primehost/))
* Postdoctoral researcher, DaSciM, LIX, École Polytechnique, March-May 2019 ("Jeune Postdoc" scholarship)
* Ph.D. researcher, DaSciM, LIX, École Polytechnique, 2015-2019

Awards
======
* Best Paper Award, GREEN-AI Workshop @ ECML-PKDD 2026
* Best Paper Award, SemEval-2026 Task 6 @ ACL 2026
* Best Paper Award, TextGraphs Workshop @ NAACL 2018
* Top Reviewer, NeurIPS 2026
* OpenAI Researcher Access Program credits, 2024
* Data science competitions: see the [Competitions](/competitions/) page

Research interests
======
* Natural Language Processing, Text Mining
* Machine Learning, Deep Learning
* Graph Mining, Network Science
* Big Data, Data Science

Academic service
======
* 2026: Reviewer, ARR, ICLR, NeurIPS (Top Reviewer)
* 2025: Area Chair, ARR; Reviewer, ICLR
* 2024: Reviewer, ARR
* 2019: Reviewer, LLD @ ICLR, NAACL
* 2018: Reviewer, NIPS, WWW, EMNLP, ECML-PKDD; Program Committee, Demonstration tracks of EMNLP 2018 and ECML-PKDD 2018
* 2017: Reviewer, AAAI, LLD @ NIPS, EMNLP
* 2016: Reviewer, AAAI, WSDM, IC<sup>2</sup>S<sup>2</sup>

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>

Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
