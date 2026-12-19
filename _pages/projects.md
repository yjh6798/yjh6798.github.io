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
  max-width: 900px;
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
  max-width: 900px;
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

<p>My research focuses on developing active and intelligent medical systems that can navigate complex biological environments, respond to local physiological conditions, and perform therapeutic functions inside the body. Across medical micro/nanorobotics, in vivo biofabrication, and nanomedicine, I seek to control how engineered materials are transported, localized, and activated within biological systems. The long-term goal is to advance these technologies toward clinical translation for precise, minimally invasive, and patient-specific therapeutic intervention.</p>

</div>

<div class="research-section">

<h2>Medical Micro/Nanorobots</h2>

<p>Medical micro- and nanorobotic systems provide new approaches for active transport, targeted delivery, and minimally invasive therapy. A major challenge in this area is overcoming biological barriers that limit conventional drug delivery, including vascular barriers, dense tissue microenvironments, and restricted tissue interfaces. Responsive materials, physical actuation, molecular targeting, and imaging-guided evaluation can improve transport, localization, and therapeutic control within the body. My interest is in developing micro/nanorobotic systems that can navigate complex biological environments, respond to physiological conditions, and provide localized therapeutic functions.</p>

<div class="robot-figures">
  <figure>
    <img src="{{ '/assets/img/research/brainbot.webp' | relative_url }}" width="2048" height="1229" alt="BrainBot cutaway and transport across the blood-brain barrier">
    <figcaption>
      <strong>BrainBot</strong>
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

<p>Imaging-guided in vivo biofabrication aims to construct functional biomaterials directly within target tissues through minimally invasive approaches. Current tissue engineering strategies often rely on ex vivo fabrication followed by surgical implantation, which can limit their adaptability to deep, irregular, moving, and patient-specific tissue environments. Focused ultrasound provides a means to control material formation within biological tissues, together with responsive bioinks and image-guided printing. I am particularly interested in developing in vivo fabrication methods that can adapt to complex anatomy and tissue motion for precise formation of functional biomaterials.</p>

</div>

<div class="research-section">

<h2>Nanomedicine and Biointerfaces</h2>

<p>Nanomedicine and biointerface research provides a foundation for designing materials that function effectively within biological systems. Nanomaterial properties such as composition, morphology, surface chemistry, and biodegradability can strongly influence biological transport, cellular interactions, imaging performance, and therapeutic activity. Biodegradable nanomaterials, molecular imaging, responsive nanosensors, and engineered material interfaces provide useful tools for controlling these interactions. My interest is in designing functional nanomaterials that can respond to biological environments and support precision diagnosis, therapy, and broader applications in micro/nanorobotics and in vivo biofabrication.</p>

</div>

</div>
