---
layout: project
title: Fast MRI-only Comprehensive Musculoskeletal Imaging
description: Seeing the previously unseen. Reducing cost, streamlining workflow, and eliminating ionizing radiation exposure.
img: assets/proj/canon_2_ute/canon_2_ute.png
importance: 2
category: Canon
social: true
substack: true
---

> Both MRI and CT are traditionally required for comprehensive evaluation of soft tissue and bony structures. However, advances in MRI, including multi-echo ultrashort echo time (UTE), conjugate-gradient SENSE, and deep learning–based reconstruction, now enable a comprehensive MRI-only musculoskeletal (MSK) examination in under 10 minutes. 
> 
> This reduces cost, streamlines clinical workflow, and eliminates ionizing radiation exposure, especially important for pediatric and pregnant patients and for individuals requiring repeated CT imaging.

# Latest News

<figure>
  <img src="/assets/proj/canon_2_ute/rsna2026_education_exhibits_title_slide_V2.png" alt="RSNA 2026 Education Exhibits Title Slide" style="max-width: 100%; height: auto;">
  <figcaption style="font-size: 0.85em; font-style: italic; text-align: center;">RSNA 2026 Education Exhibits Digital Presentation.</figcaption>
</figure>

<figure>
  <img src="/assets/proj/canon_2_ute/rsna2026_mecho_ute_talk_title_slide.png" alt="RSNA 2026 Scientific Oral Presentation" style="max-width: 100%; height: auto;">
  <figcaption style="font-size: 0.85em; font-style: italic; text-align: center;">RSNA 2026 Scientific Oral Presentation.</figcaption>
</figure>

<div class="video-container" style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 2rem 0 0;">
  <iframe 
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
    src="https://www.youtube.com/embed/-c1TVBGnxXM" 
    frameborder="0" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen>
  </iframe>
</div>
<div style="font-size: 0.85em; font-style: italic; text-align: center; margin-bottom: 2rem;">T2* decay of typical musculoskeletal tissues and Echo times (TEs) of the multi-echo UTE sequence. (see on <a href="https://youtu.be/-c1TVBGnxXM" target="_blank">YouTube</a> directly if the video does not load).</div>

<div class="video-container" style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 2rem 0 0;">
  <iframe 
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
    src="https://www.youtube.com/embed/YLaz4P1-KOs" 
    frameborder="0" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen>
  </iframe>
</div>
<div style="font-size: 0.85em; font-style: italic; text-align: center; margin-bottom: 2rem;">K-space trajectories of UTE MRI. (see on <a href="https://youtu.be/YLaz4P1-KOs" target="_blank">YouTube</a> directly if the video does not load).</div>


<figure>
  <img src="/assets/proj/canon_2_ute/ute_kspace.gif" alt="UTE k-space" style="max-width: 100%; height: auto;">
  <figcaption style="font-size: 0.85em; font-style: italic; text-align: center;">K-space trajectories of UTE MRI.</figcaption>
</figure>


This work addresses **three interrelated challenges** in musculoskeletal (MSK) imaging. 

# Economic trends
**First**, Medicare and Medicaid reimbursement for MRI has steadily declined. Huang et al. (*Clinical Imaging, 2025*) reported that reimbursement for extremity MRI in 2025 has decreased by up to 77% compared with its peak in 2004. These economic pressures motivate the development of faster MSK MRI examinations.
<figure>
  <img src="/assets/proj/canon_2_ute/pic1.png" alt="Comprehensive MRI-only MSK Exam" style="max-width: 100%; height: auto;">
</figure>

# Gaps in clinical MSK imaging

**Second**, short-T2 tissues including tendons, ligaments, and menisci are poorly visualized by CT and they are indirectly visualized as signal voids by standard-of-care routine MSK MRI, until relatively late stages of injury or disease, when they appear hyperintense or morphologically deformed on conventional MRI. Earlier visualization and quantitative assessment of short-T2 tissues would enable not only earlier detection but also more objective evaluation of disease progression and treatment response.
<figure>
  <img src="/assets/proj/canon_2_ute/pic2.png" alt="Comprehensive MRI-only MSK Exam" style="max-width: 100%; height: auto;">
</figure>

# Clinical needs 

**Third**, when comprehensive assessment of both bone and soft tissue is required, patients typically undergo both CT and MRI examinations. Although MRI may not fully replace CT, MRI-derived CT-like bone-weighted images can, when appropriate, obviate the need for a CT scan, thereby streamlining clinical workflow, reducing costs, and eliminating ionizing radiation exposure, particularly important for pediatric and pregnant patients and for individuals requiring repeated CT imaging.
<figure>
  <img src="/assets/proj/canon_2_ute/pic3.png" alt="Comprehensive MRI-only MSK Exam" style="max-width: 100%; height: auto;">
</figure>

# Current states

Zero-echo-time (ZTE) and single-echo ultrashort-echo-time (UTE) techniques have demonstrated the ability to provide CT-like bone-weighted contrast; however, they do not provide assessment of short-T2 tissues. Multi-echo UTE allows simultaneous generation of CT-like contrast and quantitative T2* mapping of short-T2 tissues, but its clinical adoption has been limited because of long scan times and insufficient spatial resolution.

# Our proposed solution

In this work, we demonstrate the feasibility of a fast, 2-minute multi-echo UTE acquisition that provides CT-like bone-weighted contrast and quantitative T2* mapping of short-T2 tissues. With the integration of deep learning-based reconstruction ([MRI-DLR](https://hdocmsu.github.io/projects/canon_1_dlr/)), routine MSK MRI can be completed in under 8 minutes. Together, this enables a comprehensive MRI-only MSK examination in under 10 minutes.
<figure>
  <img src="/assets/proj/canon_2_ute/pic4.png" alt="Comprehensive MRI-only MSK Exam" style="max-width: 100%; height: auto;">
</figure>

# A vision for the future
Total scan time can be further reduced by combining a 2-minute multi-echo UTE acquisition with an abbreviated musculoskeletal (MSK) MRI protocol, in which sequences are selected to maximize diagnostic yield per unit scan time. The abbreviated MSK-MRI protocol is indication-specific and can be completed in well under 3 minutes.
<figure>
  <img src="/assets/proj/canon_2_ute/pic5.png" alt="Comprehensive MRI-only MSK Exam" style="max-width: 100%; height: auto;">
</figure>

<figure>
  <img src="/assets/proj/canon_2_ute/DLR_FastKnee.png" alt="Fast Knee MRI" style="max-width: 100%; height: auto;">
  <figcaption style="font-size: 0.85em; font-style: italic; text-align: center;">DLR-enabled fast knee MRI. Source: <strong>Hung P. Do</strong> et al., "Deep Learning Denoising Reconstruction Enables up to 2X Scan Time Reduction while Maintaining Image Quality for Musculoskeletal MRI", ISMRM 2023.</figcaption>
</figure>

<figure>
  <img src="/assets/proj/canon_2_ute/DLR_FastAnkle.png" alt="Fast Ankle MRI" style="max-width: 100%; height: auto;">
  <figcaption style="font-size: 0.85em; font-style: italic; text-align: center;">DLR-enabled fast ankle MRI. Source: <strong>Hung P. Do</strong> et al., "Deep Learning Denoising Reconstruction Enables up to 2X Scan Time Reduction while Maintaining Image Quality for Musculoskeletal MRI", ISMRM 2023.</figcaption>
</figure>

<figure>
  <img src="/assets/proj/canon_2_ute/DLR_FastShoulder.png" alt="Fast Shoulder MRI" style="max-width: 100%; height: auto;">
  <figcaption style="font-size: 0.85em; font-style: italic; text-align: center;">DLR-enabled fast shoulder MRI. Source: <strong>Hung P. Do</strong> et al., "Deep Learning Denoising Reconstruction Enables up to 2X Scan Time Reduction while Maintaining Image Quality for Musculoskeletal MRI", ISMRM 2023.</figcaption>
</figure>

Together, this approach enables a comprehensive, MRI-only MSK examination in under 10 minutes. As a result, a single MRI-only exam can provide information traditionally obtained from both MRI and CT, while achieving CT-like throughput. This capability has the potential to position MRI as a first-line imaging modality, particularly by reducing or eliminating the need for subsequent MRI and/or CT examinations.

<div class="slides">
  <iframe class="slides-pdf"
    src="/assets/pdf/slides/rsna2026_mecho_ute_talk_rev5.1_HTML.pdf"
    allowfullscreen loading="lazy" title="ISMRM 2025 slides"
    height="750px"></iframe>
  <div class="slides-swipe">
    <img src="/assets/proj/canon_2_ute/rsna2026_mecho_ute_talk_title_slide.png" alt="Slide 1" loading="lazy">
    <!-- add one <img> per slide -->
  </div>
  <p><a href="/assets/pdf/slides/rsna2026_mecho_ute_talk_rev5.1_HTML.pdf">Download PDF</a></p>
</div>

# Preprint (under peer review)
<ul>
<li><strong>HP Do</strong>, et al. "Accelerated 2-Minute Multi-Echo UTE MRI for Simultaneous CT-Like Bone Imaging and Quantitative Short-T2* Mapping." medRxiv 2026.08.18.26360232; doi: <a href="https://doi.org/10.64898/2026.08.18.26360232" target="_blank">[10.64898/2026.08.18.26360232]</a></li>
</ul>

# Software tutorial
<ul>
<li><strong>HP Do</strong> (Feb. 08, 2026). "cgsense2023: A Step-by-Step Tutorial to Conjugate Gradient Sensitivity Encoding (CG-SENSE) MRI." Zenodo. doi: <a href="https://doi.org/10.5281/zenodo.18526383" target="_blank">[10.5281/zenodo.18526383]</a> <a href="https://pypi.org/project/cgsense2023/" target="_blank">[PyPI Project Page]</a></li>
</ul>

# Educational poster
<ul>
<li><strong>HP Do</strong>, et al. "Radial MRI: Characteristic Artifacts and Clinical Applications for 2-Minute Simultaneous CT-Like Bone Imaging and T2* Mapping." Proceedings of the Radiological Society of North America Education Exhibits, Chicago, Dec 2026</li>
</ul>

# Whitepaper
<ul>
<li><strong>HP Do</strong>. "Good to Know: Multi-echo Ultrashort Echo Time (UTE)." Canon Medical Systems Corporation, Japan, Mar 2022. <a href="/assets/pdf/whitepapers/G2K_UTE_final.pdf" target="_blank">[PDF]</a> <a href="https://global.medical.canon/products/magnetic-resonance/good-to-know#ultrashort" target="_blank">[HTML]</a></li>
</ul>


# Peer-reviewed publications and talks:
<ul>
<li><strong>HP Do</strong>, et al. "Two-minute Multi-Echo UTE for Simultaneous CT-like Bone-weighted Imaging and Quantitative T2* Mapping.” The Radiological Society of North America (RSNA) Scientific Session, Chicago, Nov 2026.</li>
<li><strong>HP Do</strong>, et al. "Accelerated 1.2-minute 4-echo UTE-based CT-like Imaging using CG-SENSE and Deep Learning-based Denoising Reconstruction (DLR).” International Society for Magnetic Resonance in Medicine Scientific Meeting, Hawaii, May 2025. <a href="/assets/pdf/slides/HungDo_ismrm25_ute_talk.pdf" target="_blank">[SLIDES-PDF]</a> <a href="https://youtu.be/VUuOUfhyGZk" target="_blank">[VIDEO-YouTube]</a></li>
<li><strong>HP Do</strong>, et al. "Accelerated 2-3-Minute Multi-echo Ultra-short Echo Time (mecho UTE) using Conjugate Gradient SENSE (CG-SENSE) Reconstruction.” The Radiological Society of North America (RSNA) Scientific Session, Chicago, Nov 2023. <a href="/assets/pdf/slides/HungDo_rsna23_talk_ute_cgsense_rev5.1_toHTML.pdf" target="_blank">[SLIDES-PDF]</a> <a href="https://youtu.be/i2oL1sIr0x8" target="_blank">[VIDEO-YouTube]</a></li>
<li><strong>HP Do</strong>, et al. "Eleven-minute Comprehensive MSK Imaging Using Deep Learning Reconstruction (DLR) and Multi-echo Ultrashort Echo-Time (UTE)." The Radiological Society of North America (RSNA) Scientific Session, Chicago, Nov 2022. <a href="/assets/pdf/slides/HungDo_rsna22_talk_rev4.0_web.pdf" target="_blank">[SLIDES-PDF]</a></li>
</ul>

# High-level overview

[Here](/assets/proj/canon_2_ute/ute_review.pdf) is the high-level overview of this project.

<div class="slides">
  <iframe class="slides-pdf"
    src="/assets/proj/canon_2_ute/ute_review.pdf"
    allowfullscreen loading="lazy" title="ISMRM 2025 slides"
    height="750px"></iframe>
  <div class="slides-swipe">
    <img src="/assets/proj/canon_2_ute/ute_review.png" alt="Slide 1" loading="lazy">
    <!-- add one <img> per slide -->
  </div>
  <p><a href="/assets/proj/canon_2_ute/ute_review.pdf">Download PDF</a></p>
</div>

<style>
  .slides { max-width: 1000px; margin: 0 auto; text-align: center; }
  .slides-pdf { width: 100%; aspect-ratio: 16 / 9; border: 0; display: block; }
  .slides-swipe { display: none; }

  @media (max-width: 800px), (pointer: coarse) {
    .slides-pdf { display: none; }
    .slides-swipe {
      display: flex;
      overflow-x: auto;
      scroll-snap-type: x mandatory;
      gap: 8px;
      -webkit-overflow-scrolling: touch;
    }
    .slides-swipe img {
      flex: 0 0 100%;
      width: 100%;
      height: auto;
      scroll-snap-align: center;
      border-radius: 6px;
    }
  }
</style>