---
title: "研究与项目"
permalink: /projects/
author_profile: false
wide: true
lang: zh
translation_url: /en/projects/
translation_label: English
seo_title: "研究与项目"
excerpt: "机器人实机视觉, 多模态检索, 扩散模型伪影分析与边缘端部署的项目证据, 实验结果和贡献边界."
---

<p class="project-intro">这里不按时间简单罗列经历, 而是呈现我处理过的问题, 亲自承担的工作, 可核验结果和失败结论. 团队项目中的整体指标与个人贡献分开标注.</p>

<nav class="project-jump" aria-label="项目导航">
  <a href="#robomaster">RoboMaster 实机视觉</a>
  <a href="#ralu">RALU 伪影分析</a>
  <a href="#fashionam">FashionAM 多模态检索</a>
  <a href="#course-projects">课程项目</a>
</nav>

<section class="project-case" id="robomaster">
  <header class="project-case__header">
    <div>
      <span class="project-tag">旗舰工程 · 2023.09 - 2025.08</span>
      <h2>RoboMaster 自动瞄准视觉系统</h2>
    </div>
    <span class="project-role">视觉组组员, 后任组长</span>
  </header>

  <div class="artifact-status" aria-label="项目证据状态">
    <span><strong>公开产物</strong> 团队代码未在本页公开</span>
    <span><strong>页面证据</strong> 职责边界, 端侧指标, 现场失效与优化链路</span>
  </div>

  <div class="project-summary-grid">
    <div class="project-panel">
      <h3>问题</h3>
      <p>在 Jetson Orin NX 的资源约束下, 机器人需要在低照度, 快速运动和现场振动中完成装甲板检测, 目标状态估计与实时击打.</p>
    </div>
    <div class="project-panel">
      <h3>我的工作</h3>
      <p>负责模型训练与替换, TensorRT FP16 和 ROI 推理优化, 相机 SDK 适配, 实车数据记录, EKF 联调和低照度问题定位, 并带领视觉组完成现场维护.</p>
    </div>
  </div>

  <div class="pipeline" aria-label="机器人视觉链路">
    <span class="pipeline-step">相机与数据记录</span><span class="pipeline-arrow">→</span>
    <span class="pipeline-step">检测与 22 维输出</span><span class="pipeline-arrow">→</span>
    <span class="pipeline-step">TensorRT FP16 + ROI</span><span class="pipeline-arrow">→</span>
    <span class="pipeline-step">目标状态估计与击打</span>
  </div>

  <div class="metric-grid">
    <div class="metric-card"><strong>约 150 FPS</strong><span>640×640 推理, Jetson Orin NX</span></div>
    <div class="metric-card"><strong>+15%</strong><span>&lt;20 Lux 下相对 mAP 提升</span></div>
    <div class="metric-card"><strong>约 90%</strong><span>前哨站平均击打效率</span></div>
    <div class="metric-card"><strong>3 类平台</strong><span>英雄, 步兵与哨兵机器人</span></div>
  </div>

  <div class="project-details">
    <div>
      <h3>关键实现</h3>
      <ul>
        <li>将 YOLOv5 主干替换为 MobileNetV3, 并设计包含装甲板几何与分类信息的 22 维输出; 后续尝试 YOLO11-Pose.</li>
        <li>使用 TensorRT FP16 与 ROI 裁剪降低端侧推理开销, 配合可回放的实车数据记录定位现场失效.</li>
        <li>围绕低照度数据分布, 相机链路与模型误检开展联调, 而不是把问题限定在单一模型指标.</li>
      </ul>
    </div>
    <div class="project-note">
      <strong>贡献边界</strong>
      <p>这是团队工程. 我负责视觉链路中的上述实现, 优化与调试, 不把整车控制, 路径规划或团队奖项表述为个人成果.</p>
    </div>
  </div>

  <div class="project-next-question">
    <strong>下一步研究问题</strong>
    <p>在低照度和运动域偏移下, 能否把相机曝光, 检测置信度, 跟踪误差与端到端延迟拆成可干预变量, 用统一回放协议定位击打失败的主因?</p>
  </div>
</section>

<section class="project-case" id="ralu">
  <header class="project-case__header">
    <div>
      <span class="project-tag">科研训练 · 2025.09 - 2026.01</span>
      <h2>扩散模型加速中的伪影分析</h2>
    </div>
    <span class="project-role">实验实现, 评估与分析</span>
  </header>

  <div class="artifact-status" aria-label="项目证据状态">
    <span><strong>公开产物</strong> 实验代码未在本页公开</span>
    <span><strong>页面证据</strong> 配对指标, 运行时结论, 未被隐藏的负结果</span>
  </div>

  <div class="project-summary-grid">
    <div class="project-panel">
      <h3>问题</h3>
      <p>RALU 通过分阶段 latent upsampling 加速高分辨率生成, 但高频区域会出现网格状伪影. 目标是判断 VAE 重投影能否改善伪影, 同时保留速度优势.</p>
    </div>
    <div class="project-panel">
      <h3>我的工作</h3>
      <p>在 FLUX.1-dev 流程中实现 Stage 3 的 VAE decode, 像素空间上采样, VAE encode, patch 坐标映射与 re-noising 对照, 并完成指标与耗时分析.</p>
    </div>
  </div>

  <p class="table-scroll-hint">表格可横向滚动查看完整指标.</p>
  <div class="evidence-table-wrap" role="region" aria-label="RALU 对照实验结果" tabindex="0">
    <table class="evidence-table">
      <thead><tr><th>设置</th><th>FID ↓</th><th>CLIP-IQA ↑</th><th>效率结论</th></tr></thead>
      <tbody>
        <tr><td>原始 RALU</td><td>63.718</td><td>83.0934</td><td>保留原加速链路</td></tr>
        <tr><td>VAE 重投影</td><td><strong>47.346</strong></td><td>80.6180</td><td>编解码开销显著, 加速优势基本丢失</td></tr>
      </tbody>
    </table>
  </div>

  <div class="project-conclusion">
    <span>实验结论</span>
    <p>VAE 重投影改善了 FID 和可见网格伪影, 但 CLIP-IQA 下降且新增编解码成本. 因此它是有诊断价值的对照, 不是可直接采用的最终加速方案.</p>
  </div>

  <div class="project-note project-note--inline">
    <strong>贡献边界</strong>
    <p>RALU 的核心方法思想不属于我的个人提出. 我的贡献是实验实现, 评价, 消融与失败原因分析.</p>
  </div>

  <div class="project-next-question">
    <strong>下一步研究问题</strong>
    <p>能否在不执行完整 VAE decode-encode 往返的前提下抑制高频网格伪影, 并在相同延迟预算下比较频域约束, 局部重投影与原始 RALU?</p>
  </div>
</section>

<section class="project-case" id="fashionam">
  <header class="project-case__header">
    <div>
      <span class="project-tag">多模态检索 · 2026.03 - 2026.06</span>
      <h2>FashionAM 多轮多模态时尚检索</h2>
    </div>
    <span class="project-role">共同设计与实现, 专项训练评估</span>
  </header>

  <div class="artifact-status" aria-label="项目证据状态">
    <span><strong>公开产物</strong> 团队研究代码未在本页公开</span>
    <span><strong>页面证据</strong> 本人复现基线与项目整体指标分别标注</span>
  </div>

  <div class="project-summary-grid">
    <div class="project-panel">
      <h3>问题</h3>
      <p>真实购物对话会跨越多轮上下文并发生意图切换. 单轮 composed image retrieval 难以覆盖 text-to-image, in-shop 和 sketch-to-image 等统一检索需求.</p>
    </div>
    <div class="project-panel">
      <h3>我的工作</h3>
      <p>与队友共同设计和实现 FashionAM, 负责 MT-Fashion 训练与评估, 复现 Open-Flamingo 基线, 并在 7 类任务设置下完成指标分析.</p>
    </div>
  </div>

  <div class="metric-grid metric-grid--three">
    <div class="metric-card"><strong>26,748</strong><span>项目整体对话 sessions</span></div>
    <div class="metric-card"><strong>110,841</strong><span>项目整体对话 turns</span></div>
    <div class="metric-card"><strong>7</strong><span>统一评估任务类型</span></div>
  </div>

  <p class="table-scroll-hint">表格可横向滚动查看完整指标.</p>
  <div class="evidence-table-wrap" role="region" aria-label="FashionAM 评估结果" tabindex="0">
    <table class="evidence-table">
      <thead><tr><th>结果归属</th><th>设置</th><th>Avg R@5</th><th>Avg R@8 / 对比</th></tr></thead>
      <tbody>
        <tr><td>本人复现</td><td>Open-Flamingo 基线</td><td>33.67</td><td>Avg R@8 39.77</td></tr>
        <tr><td>项目整体</td><td>FashionAM</td><td><strong>51.01</strong></td><td>MAI: 44.93</td></tr>
        <tr><td>项目整体</td><td>ASFR mAP</td><td><strong>54.67</strong></td><td>MAI: 50.93</td></tr>
      </tbody>
    </table>
  </div>

  <div class="project-note project-note--inline">
    <strong>贡献边界</strong>
    <p>数据集构建主要由学长和另一位队友承担. 页面中的数据规模与 FashionAM 最终指标属于项目整体结果, Open-Flamingo 基线训练评估属于我的直接工作.</p>
  </div>

  <div class="project-next-question">
    <strong>下一步研究问题</strong>
    <p>在意图切换与干扰历史同时存在时, 完整语义历史是否比当前有效约束带来因果增益? 需要以对话为统计单位, 配合图库条件化的困难负例检验.</p>
  </div>
</section>

<section id="course-projects">
  <h2>可复现课程项目</h2>
  <div class="portfolio-grid portfolio-grid--two">
    <article class="portfolio-card">
      <span class="project-tag">VLM · 课程得分 110/110</span>
      <h3>LLaVA 图像字幕生成与组件分析</h3>
      <p>端到端实现视觉编码器, 连接器和语言模型训练评估流程. Attention 连接器将 CIDEr 从 0.0092 提升到 0.0308, 相比 MLP 连接器约提升 235%.</p>
      <a class="card-link" href="https://github.com/fpjo/LLaVA">查看 GitHub 仓库 →</a>
    </article>
    <article class="portfolio-card">
      <span class="project-tag">边缘部署 · 课程得分 98/100</span>
      <h3>Jetson Nano 人脸与表情交互</h3>
      <p>组合 RetinaFace-500MF, MobileFaceNet 和 MobileNetV3, 使用 TensorRT 在 Jetson Nano 4GB 上实现约 30 FPS 的端到端交互.</p>
    </article>
  </div>
</section>
