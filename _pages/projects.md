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

.nano-figures img {
  aspect-ratio: 4 / 3;
}

.biofab-figures img {
  aspect-ratio: auto;
}

.biofab-figures figcaption > em {
  display: block;
  font-size: 0.925rem;
}

@media (min-width: 760px) {
  .biofab-figures {
    grid-template-columns: minmax(0, 877fr) minmax(0, 1536fr);
  }

  .nano-figures {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}

@media (max-width: 759px) {
  .nano-figures img {
    aspect-ratio: auto;
  }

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

<p>My research integrates materials science, robotics, and biomedical engineering to develop minimally invasive technologies for precision medicine. A central goal is to establish control over how materials and devices move, form, and interact with biological systems across multiple length scales. By combining functional materials, external energy sources, and biological recognition mechanisms, I seek to develop intelligent medical systems capable of navigating complex physiological environments, performing localized therapeutic functions, and adapting to the dynamic conditions of living tissues.</p>

</div>

<div class="research-section">

<h2>Medical Micro/Nanorobots</h2>

<p>Medical micro- and nanorobots offer new opportunities to actively navigate biological environments and deliver therapeutic agents to otherwise inaccessible sites. My research focuses on engineering robotic systems that harness external energy and local biochemical cues to generate controlled motion, overcome biological barriers, and achieve targeted delivery. By integrating responsive materials, propulsion mechanisms, and molecular targeting, I aim to improve transport and localization within complex physiological environments. Beyond therapeutic delivery, I am particularly interested in developing robotic platforms that apply localized mechanical stimuli to investigate and regulate cellular behavior.</p>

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

<p>In vivo biofabrication enables the creation of functional biomaterials and devices directly within the body through minimally invasive approaches. My work integrates responsive bioinks, external energy sources such as focused ultrasound, and biomedical imaging to achieve precise spatial and temporal control over material formation. A particular focus is on engineering structures that conform to irregular and moving tissue surfaces while maintaining stable adhesion and long-term functionality. My long-term goal is to develop patches for tissue repair, drug depots for sustained local therapy, and implantable bioelectronic sensors for continuous physiological monitoring.</p>

<div class="robot-figures biofab-figures">
  <figure>
    <img src="{{ '/assets/img/research/deep-tissue-sound-printing.webp' | relative_url }}" width="2048" height="1536" loading="lazy" alt="Focused ultrasound patterns a hydrogel beneath tissue by triggering calcium release and polymer crosslinking.">
    <figcaption>
      <strong>Deep tissue sound printing</strong>
      <a href="https://doi.org/10.1126/science.adt0293"><em>Science</em> (2025)</a>
    </figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/research/dynamic-tissue-biointerfaces.webp' | relative_url }}" width="2048" height="877" loading="lazy" alt="Concept for monitoring tissue motion with a conformal magnetic hydrogel pattern and a noncontact sensor.">
    <figcaption>
      <strong>Functional biointerfaces on dynamic tissues</strong>
      <em>Research direction</em>
    </figcaption>
  </figure>
</div>

</div>

<div class="research-section">

<h2>Nanomedicine and Biointerfaces</h2>

<p>The physicochemical properties of nanomaterials play a fundamental role in determining their interactions with biological systems. My research focuses on engineering functional nanomaterials and biointerfaces by tailoring their composition, morphology, surface chemistry, and biodegradability. I investigate how these material properties influence molecular recognition, cellular adhesion, intracellular transport, and biological signaling. Understanding these relationships provides a foundation for designing materials that selectively interact with biological targets and respond to physiological cues, with applications in molecular imaging, biosensing, and precision therapeutics.</p>

<div class="robot-figures nano-figures">
  <figure>
    <img src="{{ '/assets/img/research/light-controlled-mechanosignaling.webp' | relative_url }}?v=855713b5" width="2048" height="1160" loading="lazy" alt="Light-induced changes in ligand spacing and actin organization at the cell surface">
    <figcaption>
      <strong>Light-controlled mechanosignaling</strong>
      <a href="https://doi.org/10.1016/j.bioactmat.2023.12.011"><em>Bioactive Materials</em> (2024)</a>
    </figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/research/fc-binding-catalytic-nanobeads.webp' | relative_url }}" width="2048" height="1536" loading="lazy" alt="Antibody-coated nanobead swelling and releasing palladium to activate a fluorescent reporter">
    <figcaption>
      <strong>F<sub>c</sub>-binding catalytic nanobeads</strong>
      <a href="https://doi.org/10.1016/j.bios.2025.117463"><em>Biosensors and Bioelectronics</em> (2025)</a>
    </figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/research/fusogenic-crispr-nanocarriers.webp' | relative_url }}" width="2048" height="1536" loading="lazy" alt="Lipid-coated porous silica carrier releasing CRISPR complexes through membrane fusion">
    <figcaption>
      <strong>Fusogenic CRISPR nanocarriers</strong>
      <a href="https://doi.org/10.1002/smll.202511362"><em>Small</em> (2026)</a>
    </figcaption>
  </figure>
</div>

</div>

</div>
