---
layout: about
title: About
permalink: /
subtitle: Researcher | Artificial Intelligence | Computational Biology | Statistical Physics

profile:
  align: right
  image: prof_pic.jpeg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p><strong>Harvard Medical School</strong><br>210 Longwood Avenue<br>Armenise Building, 6th Floor<br>Boston, MA 02115, USA</p>
    <p><strong>Max Planck Institute of Molecular Physiology</strong><br>Otto-Hahn-Str. 11<br>44227 Dortmund, Germany</p>

selected_papers: false # selected papers are rendered below, followed by an "All publications" link
social: false # includes social icons at the bottom of the page

announcements:
  enabled: false # news is rendered below with the timeline include instead
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

<style>
  /* Homepage-only tweaks; kept here so the theme's own files stay untouched. */
  .post-header .desc { font-weight: 700; margin-bottom: 2.5rem; }
  .post h2 { text-transform: capitalize; margin-top: 3.5rem; clear: both; scroll-margin-top: 5rem; }
  /* Venue labels (arXiv, MLST, ...) as plain outlined boxes instead of coloured badges. */
  .publications ol.bibliography li .abbr abbr { background-color: transparent !important; color: var(--global-text-color) !important; border: 1px solid var(--global-text-color); }
  .publications ol.bibliography li .abbr abbr a { color: var(--global-text-color) !important; }
  /* Addresses under the photo: smaller text, a clear gap below the photo and between the two addresses. */
  .profile .more-info { margin-top: 1.25rem; font-size: 0.8rem; line-height: 1.45; }
  .profile .more-info p { display: block; margin-bottom: 1.25rem; }
  /* Institution logos in the experience/education tables; smaller and in a narrower column on phones. */
  .logo-cell { width: 22%; text-align: right; vertical-align: middle; }
  .inst-logo { max-height: 50px; max-width: 140px; margin-left: 6px; }
  .inst-logo-pair { max-width: 70px; }
  /* "All news →" / "All publications →" links under their sections. */
  .see-all { display: inline-block; margin-top: 0.25rem; font-weight: 600; color: var(--global-text-color); text-decoration: underline; text-underline-offset: 2px; }
  .see-all:hover { color: var(--global-text-color-light); }
  @media (max-width: 575.98px) {
    .logo-cell { width: auto; padding-left: 0.25rem !important; white-space: nowrap; }
    .inst-logo { max-height: 32px; max-width: 64px; margin-left: 3px; }
    .inst-logo-pair { max-width: 34px; }
  }
  /* The bio becomes its own column beside the photo, so its text never wraps underneath it. */
  @media (min-width: 576px) { .bio { overflow: hidden; } }
</style>

<div class="bio" markdown="1">

I’m a postdoctoral researcher at [Harvard Medical School](https://hms.harvard.edu/), working in the [Sander Lab](https://www.sanderlab.org/#/) (along with the [Marks Lab](https://marks.hms.harvard.edu/)) on developing AI methods for early clinical disease risk assessment and for developing data-driven understanding of cellular processes, especially pertaining to cancer using perturbation biology methods. My work combines ideas from statistical physics and machine learning to better understand how complex structure and function emerge from noisy high-dimensional biological data – bridging scales from single cells to healthcare outcomes!

Before joining Harvard, I was a postdoctoral researcher at the [Max Planck Institute of Molecular Physiology](https://www.mpi-dortmund.mpg.de/) in Dortmund and at the [Institute for Artificial Intelligence in Medicine (IKIM)](https://ikim.nrw/) in Essen in the respective groups of [Sidney Becker](https://www.mpi-dortmund.mpg.de/research-groups/becker) and [Johannes Köster](https://koesterlab.github.io/johannes.html). I led an interdisciplinary project on next-generation epitranscriptomic and epigenetic sequencing for _de-novo_ detection of RNA and DNA modifications and for their use as early clinical biomarkers. A particular focus of my work was on inverse sequential problems with uncertainty estimation and the implementation of scalable, reproducible end-to-end workflows – from raw experimental data to clinically relevant insights.

I completed my PhD in Statistical Physics and Machine Learning at the [Institute for Theoretical Physics](https://www.uni-goettingen.de/en/200460.html) at the [Georg-August-Universität Göttingen](https://www.uni-goettingen.de/), within the [IMPRS-PBCS](https://www.uni-goettingen.de/en/58718.html), supervised by [Prof. Dr. Peter Sollich](https://www.uni-goettingen.de/en/588919.html). My doctoral research centred on theory and applications of non-equilibrium statistical field theory and ML for memory-based inference in stochastic biochemical networks in the regime of large intrinsic noise. I developed methods that integrate past information to predict accurate system dynamics, reveal hidden structure, and detect boundaries in (partially) observed bio-chemical reaction networks. During this time, I also supervised students at various levels and took full responsibility for their research projects from design to evaluation.

Feel free to explore my [publications](/publications/) or [reach out](mailto:btemoshir@gmail.com) to forge new collaborations – I’d be happy to connect. I’m especially drawn to problems where theory and data-driven applications meet, and where methods developed in physics and AI can help us ask and answer better questions about biology.

</div>

<h2 id="experience">Research Experience</h2>

<div class="table-responsive">
<table class="table table-sm table-borderless">
  <tr><th scope="row" style="width: 20%">2025 – present</th><td><strong>Specialist Postdoctoral Research Fellow</strong><br>Harvard Medical School, Harvard University</td><td class="logo-cell"><img src="/assets/img/logos/harvardmed.png" alt="Harvard Medical School logo" class="inst-logo"></td></tr>
  <tr><th scope="row">2024 – 2025</th><td><strong>Postdoctoral Research Associate</strong><br>Technical University Dortmund (MPI Dortmund) / University of Duisburg-Essen (IKIM)</td><td class="logo-cell"><img src="/assets/img/logos/mpi.jpg" alt="MPI Dortmund logo" class="inst-logo inst-logo-pair"><img src="/assets/img/logos/iikim.png" alt="IKIM Essen logo" class="inst-logo inst-logo-pair"></td></tr>
  <tr><th scope="row">2020 – 2024</th><td><strong>Predoctoral Research Associate</strong><br>Institut für Theoretische Physik, Georg-August-Universität Göttingen<br>IMPRS-PBCS Graduate School · Grade: Magna cum Laude</td><td class="logo-cell"><img src="/assets/img/logos/itp.jpg" alt="ITP Göttingen logo" class="inst-logo"></td></tr>
  <tr><th scope="row">2019</th><td><strong>Master’s Year 2 Stagiaire (Research Intern)</strong><br>Laboratoire Matières et Systèmes Complexes, Université Paris Diderot, Paris</td><td class="logo-cell"><img src="/assets/img/logos/diderot.jpg" alt="Université Paris Diderot logo" class="inst-logo"></td></tr>
  <tr><th scope="row">2018</th><td><strong>Master’s Year 1 Stagiaire (Research Intern)</strong><br>Laboratoire de Physique Théorique, École Normale Supérieure (ENS), Paris</td><td class="logo-cell"><img src="/assets/img/logos/lpens.png" alt="LPENS logo" class="inst-logo"></td></tr>
  <tr><th scope="row">2017</th><td><strong>Summer Research Intern</strong><br>DESY Hamburg</td><td class="logo-cell"><img src="/assets/img/logos/desy.png" alt="DESY logo" class="inst-logo"></td></tr>
  <tr><th scope="row">2016</th><td><strong>Bachelor’s Thesis (Research Trainee)</strong><br>European Molecular Biology Laboratory (EMBL), Heidelberg</td><td class="logo-cell"><img src="/assets/img/logos/embl.png" alt="EMBL logo" class="inst-logo"></td></tr>
  <tr><th scope="row">2015</th><td><strong>Research Intern</strong><br>Nano-bio-photonics group, Indian Institute of Science, Bangalore</td><td class="logo-cell"><img src="/assets/img/logos/iisc.png" alt="IISc logo" class="inst-logo"></td></tr>
</table>
</div>

<h2 id="education">Education</h2>

<div class="table-responsive">
<table class="table table-sm table-borderless">
  <tr><th scope="row" style="width: 20%">2020 – 2024</th><td><strong>PhD in Theoretical Physics</strong><br>Georg-August-Universität Göttingen · Grade: Magna cum Laude<br>Thesis: <a href="http://dx.doi.org/10.53846/goediss-10564">Dynamics and Machine Learning Inference using Memory in Stochastic Biochemical Reaction Networks</a></td><td class="logo-cell"><img src="/assets/img/logos/unigoe.jpg" alt="Universität Göttingen logo" class="inst-logo"></td></tr>
  <tr><th scope="row">2017 – 2019</th><td><strong>MSc in Fundamental Physics</strong><br>École Normale Supérieure, Paris · Grade: Très Bien<br>Thesis: <a href="https://iopscience.iop.org/article/10.1088/1751-8121/ab7d00">‘Place-cell’ emergence and learning of invariant data with restricted Boltzmann machines: breaking and dynamical restoration of continuous symmetries in the weight space</a></td><td class="logo-cell"><img src="/assets/img/logos/ens.png" alt="ENS Paris logo" class="inst-logo"></td></tr>
  <tr><th scope="row">2013 – 2017</th><td><strong>BSc (Research) in Physics and Biology</strong><br>Indian Institute of Science, Bangalore · Grade: Distinction<br>Thesis: <a href="https://www.researchgate.net/publication/377751997">Theoretical Models for Nuclear Pore Complex Assembly and Validation with Fluorescence Microscopy Experiments</a></td><td class="logo-cell"><img src="/assets/img/logos/iisc.png" alt="IISc logo" class="inst-logo"></td></tr>
</table>
</div>

<h2 id="news">News</h2>

{% include news_timeline.liquid limit=5 %}

<a class="see-all" href="/news/">All news →</a>

<h2 id="selected-publications">Selected Publications</h2>

{% include selected_papers.liquid %}

<a class="see-all" href="/publications/">All publications →</a>
