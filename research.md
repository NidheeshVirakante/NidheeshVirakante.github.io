---
layout: default_modified
title: Research | Nidheesh Virakante
description: A Brief Description of Ongoing Research Works
permalink: /research.html
---


# Research

{::nomarkdown}
<p class="research-intro">I use atomistic simulations (lattice dynamics and molecular dynamics) to study phonon-mediated thermal energy transport in materials for energy applications. Phonons, the quantized lattice vibrations, are the dominant heat carriers in non-metallic crystalline materials.</p>

<p class="research-links"><a href="{{ '/JIISC_2025.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">Read our review paper (PDF)</a></p>

<figure class="research-figure">
<img src="{{ '/Diatomic_chain.gif' | relative_url }}" alt="Animation of atoms vibrating in a diatomic chain, illustrating phonons" loading="lazy">
<figcaption>Animation of atoms vibrating in a diatomic chain, illustrating phonons [Source: <a href="https://en.wikipedia.org/wiki/Phonon" target="_blank" rel="noopener noreferrer">Wikipedia]</a>.</figcaption>
</figure>

<div class="topic-grid" id="topics">
<a class="topic-card" href="#nuclear-fuels">
<span class="topic-name">Nuclear fuel materials</span>
<span class="topic-desc">Heat transport in thorium dioxide (ThO₂), pristine and with defects.</span>
<span class="topic-count">3 projects</span>
</a>
<a class="topic-card" href="#ultralow">
<span class="topic-name">Ultralow thermal conductivity</span>
<span class="topic-desc">Rattling modes, guest dynamics and clathrates.</span>
<span class="topic-count">3 projects</span>
</a>
<a class="topic-card" href="#methods">
<span class="topic-name">Methods &amp; machine learning</span>
<span class="topic-desc">Higher-order theory, four-phonon convergence and ML potentials.</span>
<span class="topic-count">3 projects</span>
</a>
</div>

<!-- ============ SECTION 1: Nuclear fuels ============ -->
<section class="research-section" id="nuclear-fuels">
<h2>Nuclear fuel materials: ThO₂</h2>
<p class="section-blurb">Actinide oxides such as uranium dioxide and mixed oxides are the main fuels in nuclear reactors worldwide. Thorium dioxide (ThO₂) is a promising alternative, and its thermal conductivity directly affects reactor safety and efficiency.</p>

<details class="project">
<summary>
<span class="project-head">
<span class="project-title">Revisiting thermal transport in ThO₂ using higher-order thermal transport physics</span>
<span class="project-teaser">How temperature-dependent force constants, phonon renormalization and four-phonon scattering change the predicted conductivity.</span>
</span>
<span class="badge badge-published">Published · Comput. Mater. Sci. 2025</span>
</summary>
<div class="project-body">
<p>The effect of higher-order thermal transport physics (temperature-dependent interatomic force constants, phonon renormalization, and four-phonon scattering) on phonon frequencies and lattice thermal conductivity of ThO₂ is explored using the LDA, PBE, and PBEsol exchange–correlation functionals. Upon renormalization, optical phonon frequencies stiffen while acoustic modes remain unchanged. Thermal conductivity computed with LDA and PBEsol is within 5% of experiment at 300 K, whereas PBE underpredicts it by 25%. Temperature-dependent force constants and renormalized frequencies significantly affect the conductivity at higher temperatures (40% difference at 1000 K), whereas four-phonon processes have a smaller effect (about 10% at 1000 K).</p>
<img src="{{ '/cms2025.PNG' | relative_url }}" alt="Key figure from the 2025 Computational Materials Science paper on ThO₂" loading="lazy">
<p class="project-links">
<a href="https://doi.org/10.1016/j.commatsci.2025.113882" target="_blank" rel="noopener noreferrer">DOI</a>
<a href="{{ '/CompMatSci_2025.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">PDF</a>
</p>
</div>
</details>

<details class="project">
<summary>
<span class="project-head">
<span class="project-title">Considerations for ab-initio based thermal conductivity prediction of ThO₂</span>
<span class="project-teaser">DFT and DFPT based lattice thermal conductivity of ThO₂ and the role of temperature-dependent force constants.</span>
</span>
<span class="badge badge-published">Published · IHMTC 2023</span>
</summary>
<div class="project-body">
<p>Ab initio calculations are used to determine the lattice thermal conductivity of ThO₂ at different temperatures. Density functional perturbation theory (DFPT) and density functional theory (DFT), along with lattice dynamics calculations, predict the harmonic and anharmonic phonon properties, which are then used to calculate the thermal conductivity. The results agree well with experimentally reported values. The effect of temperature-dependent interatomic force constants (IFCs) is also investigated, and these IFCs are found to affect the accuracy of the predicted conductivity of ThO₂ crystals.</p>
<img src="{{ '/ihmtc.PNG' | relative_url }}" alt="Key figure from the 2023 IHMTC conference paper on ThO₂" loading="lazy">
<p class="project-links">
<a href="https://doi.org/10.1615/ihmtc-2023.340" target="_blank" rel="noopener noreferrer">DOI</a>
<a href="{{ '/IHMTC_2023_final.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">PDF</a>
<a href="https://ishmtdigitallibrary.com/conferences/1654896405e56590,4869f8107409fb40,0a91fd4e3534321c.html" target="_blank" rel="noopener noreferrer">Conference page</a>
</p>
</div>
</details>

<details class="project">
<summary>
<span class="project-head">
<span class="project-title">Effect of defects on thermal energy transport in ThO₂</span>
<span class="project-teaser">Machine-learning force fields with molecular dynamics for ThO₂ with point defects.</span>
</span>
<span class="badge badge-progress">In progress</span>
</summary>
<div class="project-body">
<p>Nuclear fuels are irradiated during reactor use, which creates crystal defects. These defects act as additional scattering channels for heat-carrying phonons and limit thermal conductivity, so modelling them and their interaction with phonons is crucial. Here, machine-learning force-field (MLFF) assisted molecular dynamics simulations are used to compute thermal transport in ThO₂ with defects. The widely used NEP and SOAP-GAP models were tested for accuracy, and both perform robustly, with NEP performing comparatively better. These models can be used reliably with molecular dynamics to study thermal transport in ThO₂ with point defects.</p>
<img src="{{ '/defects.PNG' | relative_url }}" alt="Figure from ongoing work on thermal transport in ThO₂ with point defects" loading="lazy">
</div>
</details>

<p class="back-top"><a href="#topics">↑ Back to topics</a></p>
</section>

<!-- ============ SECTION 2: Ultralow thermal conductivity ============ -->
<section class="research-section" id="ultralow">
<h2>Ultralow thermal conductivity materials</h2>
<p class="section-blurb">Materials that conduct heat very poorly matter for thermal management and thermoelectric energy conversion. I study the atomic-scale mechanisms behind this behaviour, from rattling atoms to rotating guest molecules.</p>

<details class="project">
<summary>
<span class="project-head">
<span class="project-title">Ultralow lattice thermal conductivity in Tl-based chalcogenides via rattling-driven phonon localization</span>
<span class="project-teaser">Heavy rattling Tl atoms localize low-frequency modes and suppress heat-carrying acoustic phonons.</span>
</span>
<span class="badge badge-published">Published · Phys. Rev. B 2026</span>
</summary>
<div class="project-body">
<p>A first-principles study of lattice thermal transport in the tetragonal chalcogenides Tl₂CdSnTe₄, Tl₂CdGeTe₄ and Tl₂HgSnSe₄. Their ultralow thermal conductivity originates from pronounced rattling of Tl atoms, which localizes low-frequency vibrational modes and strongly suppresses heat-carrying acoustic phonons. Combining heavy-atom rattling, strain and compositional tuning is shown to be an effective route to phonon engineering in this class of materials.</p>
<p class="project-links">
<a href="https://doi.org/10.1103/wh1q-59bc" target="_blank" rel="noopener noreferrer">DOI</a>
<a href="{{ '/prb-2026.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">PDF</a>
</p>
</div>
</details>

<div class="project project--static">
<span class="project-head">
<span class="project-title">Guest rotational dynamics and thermal transport in molecular crystals</span>
<span class="project-teaser">How the rotation of guest molecules affects heat transport in molecular crystals.</span>
</span>
<span class="badge badge-progress">In progress</span>
</div>

<div class="project project--static">
<span class="project-head">
<span class="project-title">Temperature dependence of lattice thermal conductivity in clathrates</span>
<span class="project-teaser">Understanding the temperature-dependence trend of conductivity in clathrate systems.</span>
</span>
<span class="badge badge-progress">In progress</span>
</div>

<p class="back-top"><a href="#topics">↑ Back to topics</a></p>
</section>

<!-- ============ SECTION 3: Methods and machine learning ============ -->
<section class="research-section" id="methods">
<h2>Methods &amp; machine learning</h2>
<p class="section-blurb">Accurate and affordable thermal transport predictions need the right physics and efficient numerics. This work covers higher-order lattice dynamics theory, convergence of four-phonon calculations and machine-learning potentials.</p>

<details class="project">
<summary>
<span class="project-head">
<span class="project-title">Higher-order thermal transport theory for phonon thermal transport in semiconductors</span>
<span class="project-teaser">Tutorial review of lattice-dynamics theory beyond three-phonon scattering.</span>
</span>
<span class="badge badge-published">Published · J. Indian Inst. Sci. 2025</span>
</summary>
<div class="project-body">
<p>A tutorial-style review of the higher-order developments in lattice dynamics theory used with the Boltzmann transport equation to describe heat transport in periodic semiconducting solids. It explains why the lowest-order theory (three-phonon scattering only, with atoms sampled around static equilibrium positions) can fail, presents prominent success cases and recommendations for different material systems, and discusses data-driven ways to accelerate these demanding calculations.</p>
<p class="project-links">
<a href="https://arxiv.org/abs/2505.23307" target="_blank" rel="noopener noreferrer">arXiv</a>
<a href="{{ '/JIISC_2025.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">PDF</a>
</p>
</div>
</details>

<details class="project">
<summary>
<span class="project-head">
<span class="project-title">Four-phonon thermal conductivity: numerical sensitivities, convergence and machine-learning acceleration</span>
<span class="project-teaser">Considerations for converged four-phonon calculations, and how machine learning can speed them up.</span>
</span>
<span class="badge badge-published">Published · J. Appl. Phys. 2026</span>
</summary>
<div class="project-body">
<p>Examines how numerical choices affect four-phonon thermal conductivity calculations based on the Boltzmann transport equation, how to reach converged results, and how machine learning can accelerate the computation.</p>
</div>
</details>

<details class="project">
<summary>
<span class="project-head">
<span class="project-title">Thermal transport in diamond and a hard carbon allotrope with machine-learning potentials</span>
<span class="project-teaser">Machine-learning-driven atomistic simulations of thermal transport in carbon materials.</span>
</span>
<span class="badge badge-published">Published · Comput. Mater. Sci. 2026</span>
</summary>
<div class="project-body">
<p>Uses machine-learning-driven atomistic simulations to study the thermal transport properties of diamond and a hard carbon allotrope.</p>
</div>
</details>

<p class="back-top"><a href="#topics">↑ Back to topics</a></p>
</section>
{:/nomarkdown}
