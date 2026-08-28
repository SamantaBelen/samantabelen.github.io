---
permalink: /
title: "Samanta Rodriguez"
excerpt: "Robotics researcher working on tactile perception and robot learning."
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<div class="hero" markdown="0">
  <p class="hero__eyebrow">Ph.D. in Robotics &middot; University of Michigan</p>
  <p class="hero__lead">I build learned perception systems that let robots understand contact — and reuse what they learn across different tactile hardware.</p>
</div>

I recently completed my Ph.D. in Robotics at the University of Michigan, where I worked in the [MMINT Lab](https://mmintlab.com) with [Prof. Nima Fazeli](https://www.mmintlab.com/people/nima-fazeli/) and [Prof. Andrew Owens](https://andrewowens.com/). My work sits at the intersection of **generative models, representation learning, and real-robot manipulation**.

The problem I keep coming back to is a practical one: touch sensors change constantly, and every hardware change throws away the models and policies built on the previous sensor. I develop methods that translate tactile signals between sensors and learn sensor-agnostic representations, so a policy trained on one sensor keeps working on another — **without retraining**.

**I'm looking for research and engineering roles in industry**, in robot learning, multimodal perception, or tactile sensing. The fastest way to reach me is [email](mailto:samanrod@umich.edu).

<div class="btn-row" markdown="0">
  <a class="btn--pill btn--solid" href="/files/Samanta_CV.pdf"><i class="fas fa-file-alt" aria-hidden="true"></i> Download CV</a>
  <a class="btn--pill" href="https://scholar.google.com/citations?user=40qJCVcAAAAJ&hl=en"><i class="ai ai-google-scholar" aria-hidden="true"></i> Google Scholar</a>
  <a class="btn--pill" href="https://github.com/samantabelen"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a>
  <a class="btn--pill" href="mailto:samanrod@umich.edu"><i class="fas fa-envelope" aria-hidden="true"></i> Email</a>
</div>

## What I work on

<div class="focus-grid" markdown="0">
  <div class="focus-card">
    <h3>Generative cross-sensor transfer</h3>
    <p>Diffusion models that translate tactile signals between heterogeneous sensors, enabling zero-shot reuse of RL and imitation-learning policies on new hardware.</p>
  </div>
  <div class="focus-card">
    <h3>Self-supervised representation learning</h3>
    <p>Contrastive pretraining over paired tactile data to build sensor-agnostic latent spaces that transfer to classification and pose estimation without task labels.</p>
  </div>
  <div class="focus-card">
    <h3>Real-robot manipulation</h3>
    <p>End-to-end experiments on a KUKA LBR iiwa across GelSlim, Soft Bubble, GelSight and DIGIT sensors — data collection, evaluation, and deployment on real tasks.</p>
  </div>
</div>

## Selected work

<div class="project-grid" markdown="0">
  <a class="project-card" href="/publication/2025-08-01-cross-sensor-touch-generation">
    <img class="project-card__media" src="/images/projects/t2d2/t2d2_bc.gif" alt="Cross-Sensor Touch Generation" loading="lazy">
    <span class="project-card__body">
      <span class="project-card__venue">CoRL 2025</span>
      <span class="project-card__title">Cross-Sensor Touch Generation</span>
      <span class="project-card__note">Zero-shot transfer of manipulation policies across tactile sensors, via paired diffusion and unpaired depth-bridged translation.</span>
    </span>
  </a>
  <a class="project-card" href="/publication/2024-08-01-cctp">
    <img class="project-card__media" src="/images/projects/cttp.png" alt="Contrastive Touch-to-Touch Pretraining" loading="lazy">
    <span class="project-card__body">
      <span class="project-card__venue">ICRA 2025</span>
      <span class="project-card__title">Contrastive Touch-to-Touch Pretraining</span>
      <span class="project-card__note">A sensor-agnostic tactile representation learned contrastively, supporting zero-shot classification and pose estimation.</span>
    </span>
  </a>
  <a class="project-card" href="/publication/2024-07-01-touch2touch">
    <img class="project-card__media" src="/images/projects/touch2touch.gif" alt="Touch2Touch" loading="lazy">
    <span class="project-card__body">
      <span class="project-card__venue">Preprint 2024</span>
      <span class="project-card__title">Touch2Touch</span>
      <span class="project-card__note">A diffusion model for cross-modal tactile prediction between GelSlim and Soft Bubble sensors, applied to in-hand pose estimation.</span>
    </span>
  </a>
</div>

<div class="btn-row" markdown="0">
  <a class="btn--pill" href="/publications/">All publications &rarr;</a>
</div>
