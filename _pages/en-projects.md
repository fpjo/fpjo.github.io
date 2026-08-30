---
title: "Research & Projects"
permalink: /en/projects/
author_profile: false
wide: true
lang: en
translation_url: /projects/
translation_label: 中文
seo_title: "Research and Projects"
excerpt: "Project evidence, experimental results, and contribution boundaries across on-robot vision, multimodal retrieval, diffusion-model artifact analysis, and edge deployment."
---

<p class="project-intro">This page is organized around problems, work I performed, verifiable results, and failed hypotheses rather than a chronological activity list. Team-level results and my individual contributions are labeled separately.</p>

<nav class="project-jump" aria-label="Project navigation">
  <a href="#robomaster">RoboMaster vision</a>
  <a href="#ralu">RALU artifact analysis</a>
  <a href="#fashionam">FashionAM retrieval</a>
  <a href="#course-projects">Course projects</a>
</nav>

<section class="project-case" id="robomaster">
  <header class="project-case__header">
    <div>
      <span class="project-tag">Flagship engineering · Sep. 2023 - Aug. 2025</span>
      <h2>RoboMaster auto-aim vision system</h2>
    </div>
    <span class="project-role">Vision member, later group lead</span>
  </header>

  <div class="artifact-status" aria-label="Project evidence status">
    <span><strong>Public artifact</strong> Team code is not published on this page</span>
    <span><strong>Evidence shown</strong> Contribution boundary, edge metrics, field failures, and optimization path</span>
  </div>

  <div class="project-summary-grid">
    <div class="project-panel">
      <h3>Problem</h3>
      <p>Under Jetson Orin NX constraints, a robot must detect armor plates, estimate target state, and support real-time firing despite low light, fast target motion, and mechanical vibration.</p>
    </div>
    <div class="project-panel">
      <h3>My work</h3>
      <p>Handled model training and replacement, TensorRT FP16 and ROI optimization, camera-SDK adaptation, on-robot recording, EKF integration, and low-light diagnosis, and later led field maintenance for the vision group.</p>
    </div>
  </div>

  <div class="pipeline" aria-label="Robot vision pipeline">
    <span class="pipeline-step">Camera and logging</span><span class="pipeline-arrow">→</span>
    <span class="pipeline-step">Detection and 22-D output</span><span class="pipeline-arrow">→</span>
    <span class="pipeline-step">TensorRT FP16 + ROI</span><span class="pipeline-arrow">→</span>
    <span class="pipeline-step">State estimation and firing</span>
  </div>

  <div class="metric-grid">
    <div class="metric-card"><strong>~150 FPS</strong><span>640×640 inference on Jetson Orin NX</span></div>
    <div class="metric-card"><strong>+15%</strong><span>Relative mAP below 20 Lux</span></div>
    <div class="metric-card"><strong>~90%</strong><span>Average outpost hit efficiency</span></div>
    <div class="metric-card"><strong>3 platforms</strong><span>Hero, infantry, and sentry robots</span></div>
  </div>

  <div class="project-details">
    <div>
      <h3>Key implementation</h3>
      <ul>
        <li>Replaced the YOLOv5 backbone with MobileNetV3 and designed a 22-dimensional output for armor geometry and class information; later evaluated YOLO11-Pose.</li>
        <li>Used TensorRT FP16 and ROI cropping to reduce edge inference cost, with replayable on-robot logs for diagnosing failures observed in the field.</li>
        <li>Debugged low-light distribution shift across data, camera, and model behavior instead of treating it as an isolated benchmark problem.</li>
      </ul>
    </div>
    <div class="project-note">
      <strong>Contribution boundary</strong>
      <p>This was a team system. I contributed the vision implementation, optimization, and debugging described above; I do not present full-robot control, path planning, or team awards as individual work.</p>
    </div>
  </div>

  <div class="project-next-question">
    <strong>Next research question</strong>
    <p>Under low-light and motion domain shifts, can exposure, detector confidence, tracking error, and end-to-end latency become intervention variables in a unified replay protocol for locating the dominant cause of missed shots?</p>
  </div>
</section>

<section class="project-case" id="ralu">
  <header class="project-case__header">
    <div>
      <span class="project-tag">Research training · Sep. 2025 - Jan. 2026</span>
      <h2>Artifact analysis in diffusion-model acceleration</h2>
    </div>
    <span class="project-role">Experiment implementation, evaluation, analysis</span>
  </header>

  <div class="artifact-status" aria-label="Project evidence status">
    <span><strong>Public artifact</strong> Experiment code is not published on this page</span>
    <span><strong>Evidence shown</strong> Paired metrics, runtime conclusion, and an explicitly retained negative result</span>
  </div>

  <div class="project-summary-grid">
    <div class="project-panel">
      <h3>Problem</h3>
      <p>RALU accelerates high-resolution generation through staged latent upsampling, but creates grid-like artifacts in high-frequency regions. We tested whether VAE re-projection could reduce artifacts while retaining the speed benefit.</p>
    </div>
    <div class="project-panel">
      <h3>My work</h3>
      <p>Implemented a Stage-3 control in FLUX.1-dev with VAE decoding, pixel-space upsampling, VAE encoding, patch-coordinate mapping, and re-noising, then analyzed quality metrics and runtime.</p>
    </div>
  </div>

  <p class="table-scroll-hint">Scroll horizontally to view the complete table.</p>
  <div class="evidence-table-wrap" role="region" aria-label="RALU controlled experiment results" tabindex="0">
    <table class="evidence-table">
      <thead><tr><th>Setting</th><th>FID ↓</th><th>CLIP-IQA ↑</th><th>Efficiency conclusion</th></tr></thead>
      <tbody>
        <tr><td>Original RALU</td><td>63.718</td><td>83.0934</td><td>Original acceleration path retained</td></tr>
        <tr><td>VAE re-projection</td><td><strong>47.346</strong></td><td>80.6180</td><td>Encode-decode overhead largely erased the speed benefit</td></tr>
      </tbody>
    </table>
  </div>

  <div class="project-conclusion">
    <span>Conclusion</span>
    <p>VAE re-projection improved FID and visible grid artifacts, but reduced CLIP-IQA and added substantial encoding-decoding cost. It was a useful diagnostic control, not a deployable final acceleration method.</p>
  </div>

  <div class="project-note project-note--inline">
    <strong>Contribution boundary</strong>
    <p>I did not originate the core RALU method. My contribution was experimental implementation, evaluation, ablation, and analysis of the failed speed-quality hypothesis.</p>
  </div>

  <div class="project-next-question">
    <strong>Next research question</strong>
    <p>Can high-frequency grid artifacts be reduced without a full VAE decode-encode round trip, comparing frequency constraints, local re-projection, and original RALU under the same latency budget?</p>
  </div>
</section>

<section class="project-case" id="fashionam">
  <header class="project-case__header">
    <div>
      <span class="project-tag">Multimodal retrieval · Mar. 2026 - Jun. 2026</span>
      <h2>FashionAM multi-turn multimodal fashion retrieval</h2>
    </div>
    <span class="project-role">Co-design and implementation, focused training/evaluation</span>
  </header>

  <div class="artifact-status" aria-label="Project evidence status">
    <span><strong>Public artifact</strong> Team research code is not published on this page</span>
    <span><strong>Evidence shown</strong> My reproduced baseline and project-level metrics are labeled separately</span>
  </div>

  <div class="project-summary-grid">
    <div class="project-panel">
      <h3>Problem</h3>
      <p>Real shopping dialogues span multiple turns and can switch intent. Single-turn composed image retrieval does not cover text-to-image, in-shop, and sketch-to-image needs in one system.</p>
    </div>
    <div class="project-panel">
      <h3>My work</h3>
      <p>Co-designed and implemented FashionAM with a teammate, trained and evaluated MT-Fashion, reproduced the Open-Flamingo baseline, and analyzed results across seven task settings.</p>
    </div>
  </div>

  <div class="metric-grid metric-grid--three">
    <div class="metric-card"><strong>26,748</strong><span>Project-level dialogue sessions</span></div>
    <div class="metric-card"><strong>110,841</strong><span>Project-level dialogue turns</span></div>
    <div class="metric-card"><strong>7</strong><span>Unified task types</span></div>
  </div>

  <p class="table-scroll-hint">Scroll horizontally to view the complete table.</p>
  <div class="evidence-table-wrap" role="region" aria-label="FashionAM evaluation results" tabindex="0">
    <table class="evidence-table">
      <thead><tr><th>Result owner</th><th>Setting</th><th>Avg R@5</th><th>Avg R@8 / comparison</th></tr></thead>
      <tbody>
        <tr><td>My reproduction</td><td>Open-Flamingo baseline</td><td>33.67</td><td>Avg R@8 39.77</td></tr>
        <tr><td>Project-level</td><td>FashionAM</td><td><strong>51.01</strong></td><td>MAI: 44.93</td></tr>
        <tr><td>Project-level</td><td>ASFR mAP</td><td><strong>54.67</strong></td><td>MAI: 50.93</td></tr>
      </tbody>
    </table>
  </div>

  <div class="project-note project-note--inline">
    <strong>Contribution boundary</strong>
    <p>Dataset construction was mainly handled by a senior student and another teammate. Dataset scale and final FashionAM metrics are project-level results; the Open-Flamingo baseline training and evaluation are my direct work.</p>
  </div>

  <div class="project-next-question">
    <strong>Next research question</strong>
    <p>When intent switches and distracting history coexist, does full semantic history provide a causal benefit over currently active constraints? The test should use dialogues as statistical units and gallery-conditioned hard negatives.</p>
  </div>
</section>

<section id="course-projects">
  <h2>Reproducible course projects</h2>
  <div class="portfolio-grid portfolio-grid--two">
    <article class="portfolio-card">
      <span class="project-tag">VLM · Course score 110/110</span>
      <h3>LLaVA image captioning and component analysis</h3>
      <p>Implemented the visual encoder, connector, and language-model training/evaluation pipeline end to end. An attention connector increased CIDEr from 0.0092 to 0.0308, about 235% over the MLP connector.</p>
      <a class="card-link" href="https://github.com/fpjo/LLaVA">View GitHub repository →</a>
    </article>
    <article class="portfolio-card">
      <span class="project-tag">Edge deployment · Course score 98/100</span>
      <h3>Face and expression interaction on Jetson Nano</h3>
      <p>Combined RetinaFace-500MF, MobileFaceNet, and MobileNetV3, then used TensorRT to reach approximately 30 FPS end to end on a Jetson Nano 4GB.</p>
    </article>
  </div>
</section>
