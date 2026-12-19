---
layout: page
title: Research
permalink: /projects/
description:
nav: true
nav_order: 2
---

<style>

/* Hide the automatic page title while keeping "Research" in the navigation menu */
.post-title {
  display: none;
}

.research-page {
  max-width: none;
  margin: 0;
  line-height: 1.8;
}

/* Main page title */
.research-overview-title {
  color: #111;
  font-size: 2.5rem;
  font-weight: 300;
  line-height: 1.2;
  margin-top: 0;
  margin-bottom: 2rem;
}

/* Research overview paragraph */
.research-intro {
  max-width: 100%;
  margin-bottom: 2.5rem;
}

.research-intro p {
  text-align: justify;
  margin-top: 0;
  margin-bottom: 0;
}

/* Individual research sections */
.research-section {
  margin-top: 2rem;
  margin-bottom: 2.2rem;
}

/* Section titles */
.research-section h2 {
  color: #333;
  font-size: 1.85rem;
  font-weight: 600;
  line-height: 1.25;
  border-bottom: 1px solid #d8d8d8;
  padding-bottom: 0.35rem;
  margin-top: 0;
  margin-bottom: 1.2rem;
  max-width: 100%;
}

/* Keep the figures aligned with the text column. */
.research-section p,
.robot-figures {
  width: 100%;
  max-width: 100%;
}

.research-section p {
  text-align: justify;
  margin-top: 0;
  margin-bottom: 0;
}

/* Optional images */
.research-section img {
  width: 100%;
  max-width: 100%;
  height: auto;
  display: block;
  margin: 1.2rem 0 1.4rem 0;
  border-radius: 4px;
}

.robot-figures {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.25rem;
  margin-top: 1.5rem;
  text-align: center;
}

.robot-figures figure,
.robot-figures img {
  margin: 0;
}

.robot-figures img {
  aspect-ratio: 5 / 3;
  object-fit: contain;
  background: white;
}

.robot-figures figcaption {
  margin-top: 0.6rem;
  line-height: 1.5;
  font-size: 1rem;
  color: inherit;
}

.robot-figures a {
  display: block;
  font-size: 0.925rem;
}

@media (max-width: 759px) {
  .robot-figures {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
}

/* ========================================
   DARK MODE COMPATIBILITY
   ======================================== */

/* Dark mode title colors */
html[data-theme="dark"] .research-overview-title,
html[data-theme="dark"] .research-section h2,
body[data-theme="dark"] .research-overview-title,
body[data-theme="dark"] .research-section h2,
html.dark .research-overview-title,
html.dark .research-section h2,
body.dark .research-overview-title,
body.dark .research-section h2 {
  color: #f5f5f5 !important;
}

/* Dark mode section borders */
html[data-theme="dark"] .research-section h2,
body[data-theme="dark"] .research-section h2,
html.dark .research-section h2,
body.dark .research-section h2 {
  border-bottom-color: #555 !important;
}

/* Support for system dark mode when no manual theme is set */
@media (prefers-color-scheme: dark) {
  html:not([data-theme]):not(.light) .research-overview-title,
  html:not([data-theme]):not(.light) .research-section h2 {
    color: #f5f5f5 !important;
  }

  html:not([data-theme]):not(.light) .research-section h2 {
    border-bottom-color: #555 !important;
  }
}

</style>

<div class="research-page">

<h1 class="research-overview-title">Research</h1>

<div class="research-intro">

<p>My research brings together materials science, robotics, and biomedical engineering to develop minimally invasive approaches to precision medicine. Across these fields, I study how to guide therapeutics through the body, build functional structures directly on or within tissues, and design materials that influence how cells respond to their surroundings.</p>

</div>

<div class="research-section">

<h2>Medical Micro/Nanorobots</h2>

<p>I develop micro- and nanorobots that harness external energy or local biochemical cues to move through biological environments. A central question is how active propulsion and molecular targeting can work together to help these robots cross barriers such as the blood–brain barrier and deliver therapeutics to specific sites. Beyond drug delivery, my work explores how localized mechanical forces applied by microrobots can influence cell behavior.</p>

<div class="robot-figures">
  <figure>
    <img src="{{ '/assets/img/research/brainbot.webp' | relative_url }}" width="2048" height="1229" alt="BrainBot cutaway and transport across the blood-brain barrier">
    <figcaption>
      <strong>Photothermally gated BrainBot</strong>
      <a href="https://doi.org/10.1126/scirobotics.aef1928"><em>Science Robotics</em> (2026)</a>
    </figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/research/ultrasound-microrobot.webp' | relative_url }}" width="2048" height="1227" alt="Ultrasound-driven motion and gas release from a hydrogel microrobot">
    <figcaption>
      <strong>Ultrasound-propelled microrobot</strong>
      <a href="https://doi.org/10.1038/s41467-026-80084-9"><em>Nature Communications</em> (2026)</a>
    </figcaption>
  </figure>
</div>

</div>

<div class="research-section">

<h2>In Vivo Biofabrication</h2>

<p>Fabricating biomaterials and devices directly inside the body requires precise control over where and when materials form. My work combines responsive bioinks, biomedical imaging, and external energy sources such as focused ultrasound to achieve this control. A key challenge is to create structures that conform to irregular tissue surfaces and remain attached and functional as tissues move. My long-term goal is to develop patches for tissue repair, drug depots for sustained local therapy, and implantable bioelectronic sensors for continuous physiological monitoring.</p>

</div>

<div class="research-section">

<h2>Nanomedicine and Biointerfaces</h2>

<p>How do cells recognize and respond to engineered materials? I investigate how the composition, morphology, surface chemistry, and biodegradability of nanomaterials influence molecular recognition, cell adhesion, and signaling. These relationships guide the design of materials for molecular imaging, biosensing, and precision therapeutics.</p>

</div>

</div>
