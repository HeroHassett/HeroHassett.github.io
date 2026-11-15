---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download CV (PDF)](/files/Alex_Hassett_CV.pdf) · [Download résumé (PDF)](/files/Alex_Hassett_Resume.pdf)

Education
======
* B.S. in Honors Mathematics and Computer Science, New York University, expected May 2027

Research experience
======
* **Student Researcher**, Machine Learning for Good (ML4Good) Lab, New York University - New York City, NY (September 2026-Present)
  * Work with Professor Daniel B. Neill on mathematical modeling and analysis for statistical machine learning and large language model reliability
  * Develop research designs and reproducible Python evaluations, supported by GPU computing on NYU's Torch cluster using Slurm

* **Research Intern**, NYU Courant Institute of Mathematical Sciences - New York City, NY (May 2026-October 2026)
  * Studied eigenvalue exclusion for sample covariance matrices with independent columns and dependent coordinates under Dr. Simona Diaconu
  * Developed mathematical arguments using probabilistic and spectral methods
  * Wrote a SURE research report and presented the project at NYU Courant's Summer Undergraduate Research Presentations on October 2, 2026

* **Independent Study in Mathematical Physics**, New York University - New York City, NY (2026)
  * Studied functional and matrix analysis with Dr. Chokri Manai, focusing on the quantum random energy model

* **Machine Learning Researcher**, New York University Langone Health - New York City, NY (November 2023-September 2026)
  * Preprocessed hippocampus and visual cortex neural population data using Python and MATLAB
  * Trained and fine-tuned Transformer models on time-series data using PyTorch and Lightning frameworks
  * Optimized transformer training and prediction on NYU's Torch cluster using CUDA
  * Managed virtual environments on a Linux server using Singularity and Anaconda

* **Machine Learning Consultant**, University of California San Diego OPALS - San Diego, CA (April 2023-May 2023)
  * Designed a reinforcement learning model to automate Huntington's disease research tasks
  * Co-authored an abstract accepted to the BMES 2023 Conference
  * Pretrained conditional generative adversarial network (GAN) models on the MNIST dataset
  * Instructed interns on training deep learning models with TensorFlow and Pandas

* **Research Assistant**, University of Texas Health Science Center at San Antonio - San Antonio, TX (July 2021-May 2023)
  * Assisted Professor Yidong Chen with computational biology and generative AI research
  * Created a variational autoencoder to match chemotherapeutic treatments with specific genetic expressions
  * Preprocessed and visualized genetic data using R, scikit-learn, and Matplotlib
  * Optimized training with transfer learning using Hyperas and TensorFlow

* **Research Assistant**, Oregon Health and Science University - Portland, OR (July 2020-May 2023)
  * Assisted Professor Xubo Song with computer vision research
  * Trained MobileNetV2, ResNet50, and LeNet5 convolutional neural network (CNN) architectures
  * Trained and optimized a Vision Transformer on ocular imaging data
  * First-authored an abstract published and presented at the ARVO 2023 conference


Teaching experience
======
* **Course Assistant**, Department of Mathematics, NYU Tandon School of Engineering - New York City, NY (September 2026-December 2026)
  * Develop grading rubrics and grade quizzes for approximately 236 students in Data Analysis (MA-UY 2224)

* **Exam Review Session Leader**, NYU Tandon School of Engineering - New York City, NY (September 2026-December 2026)
  * Lead Discrete Mathematics and Calculus II review sessions for groups of approximately 40 students per session
  * Explain solutions to past exams and current review problems, and answer students' questions

Publications and research reports
======
{% for category in site.publication_category %}
  {% assign entries = site.publications | where: "category", category[0] | sort: "date" | reverse %}
  {% if entries.size > 0 %}
### {{ category[1].title }}
<ul>{% for post in entries %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>
  {% endif %}
{% endfor %}

Presentations
======
* **Eigenvalue Exclusion for Sample Covariance Matrices with Dependent Entries**, Summer Undergraduate Research Presentations, NYU Courant Institute of Mathematical Sciences, October 2, 2026. [Slides](https://math.nyu.edu/media/math/filer_public/75/50/7550f2fd-fd9a-4650-af7a-2db32faf0cde/alex_hassett_presentation.pdf)

Selected software
======
* **[ClashHero](/projects/clashhero/)** (September 2026-Present)
  * Designed and implemented a Python Discord bot integrating the Clash of Clans API with activity tracking, automated alerts, clan-management tools, and roster recommendations
* **[Research Terminal Workspace](/projects/research-terminal-workspace/)** (April 2025-Present)
  * Designed and implemented a personal research environment using Python, Lua, and Fish, integrating Neovim with project environments, debugging, data inspection, plotting, and LaTeX workflows
  * Use the environment across coding and research projects


Awards
=====
<ul class="cv-awards">
  <li>
    <span>Dean's List</span>
    <span>NYU Tandon School of Engineering, 2023-2026</span>
  </li>
  <li>
      <span>Summer Undergraduate Research Experience Grant</span>
      <span>NYU Courant, 2026</span>
  </li>
  <li>
    <span>Undergraduate Summer Research Program Grant</span>
    <span>NYU Tandon School of Engineering, 2026</span>
  </li>
</ul>
