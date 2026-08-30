---
permalink: /
author_profile: false
wide: true
lang: zh
translation_url: /en/
translation_label: English
seo_title: "真实世界感知与 AI 系统"
excerpt: "南方科技大学计算机科学与技术本科生, 关注真实世界感知与 AI 系统中的可靠视觉, 多模态理解, 高效推理与边缘部署."
---

<section class="portfolio-hero">
  <div class="portfolio-hero__content">
    <p class="portfolio-kicker">2027 硕士申请 · 真实世界感知与 AI 系统</p>
    <h1>让视觉与多模态系统在真实约束下可靠工作</h1>
    <p class="portfolio-lead">我是曾子杉, 南方科技大学计算机科学与技术本科生. 我关注资源受限真实场景中的可靠视觉与多模态感知, 高效推理和系统部署. 目前通过机器人实机视觉, 多轮多模态检索和生成模型伪影分析, 探索系统为什么有效, 何时失败, 以及如何稳定落地.</p>
    <div class="profile-actions">
      <a class="btn btn--primary" href="/projects/">查看精选项目</a>
      <a class="btn btn--outline" href="/cv/">在线简历</a>
      <a class="btn btn--quiet" href="mailto:12310733@mail.sustech.edu.cn">邮件联系</a>
    </div>
  </div>
  <div class="portfolio-hero__signal" aria-hidden="true">
    <span></span><span></span><span></span>
  </div>
</section>

<div class="evidence-strip" aria-label="代表性结果">
  <div class="evidence-stat"><strong>约 150 FPS</strong><span>Jetson Orin NX, 640×640</span></div>
  <div class="evidence-stat"><strong>+15% mAP</strong><span>低照度, &lt;20 Lux</span></div>
  <div class="evidence-stat"><strong>0.0092 → 0.0308</strong><span>LLaVA 连接器 CIDEr</span></div>
</div>

<section class="reviewer-snapshot" aria-labelledby="reviewer-snapshot-title">
  <div class="reviewer-snapshot__heading">
    <span>For reviewers</span>
    <h2 id="reviewer-snapshot-title">30 秒评审速览</h2>
  </div>
  <div class="reviewer-snapshot__grid">
    <div>
      <span class="profile-period">已验证能力</span>
      <strong>视觉部署, 多模态评测, 失效定位</strong>
      <p>覆盖模型实现, 受控实验, 端侧优化和真实系统调试, 但不把控制, 规划或团队成果包装为个人贡献.</p>
    </div>
    <div>
      <span class="profile-period">工作方法</span>
      <strong>先拆变量, 再解释结果</strong>
      <p>关注基线, 对照, 消融, 运行时和失败案例, 同时报告质量改善与系统代价.</p>
    </div>
    <div>
      <span class="profile-period">硕士阶段期待</span>
      <strong>长期课题, 稳定指导, 实习连接</strong>
      <p>目标是 2-3 年的研究型培养, 以论文或长期项目积累可复现, 可部署的系统证据.</p>
    </div>
  </div>
</section>

## 我关注的问题

<div class="portfolio-grid portfolio-grid--three">
  <article class="portfolio-card">
    <span class="card-index">01</span>
    <h3>真实场景感知</h3>
    <p>在光照变化, 运动目标和有限算力下, 如何让视觉链路保持可测, 可调试和可部署?</p>
  </article>
  <article class="portfolio-card">
    <span class="card-index">02</span>
    <h3>多模态理解</h3>
    <p>如何利用视觉与语言信息完成多轮检索和图像理解, 并识别上下文与意图切换带来的失效?</p>
  </article>
  <article class="portfolio-card">
    <span class="card-index">03</span>
    <h3>效率与可靠性</h3>
    <p>当加速方法改善延迟却损伤质量时, 如何通过受控实验定位权衡, 而不是只报告最好结果?</p>
  </article>
</div>

## 精选证据

<div class="portfolio-grid portfolio-grid--featured">
  <a class="portfolio-card portfolio-card--link" href="/projects/#robomaster">
    <span class="project-tag">机器人实机视觉</span>
    <h3>RoboMaster 自动瞄准视觉系统</h3>
    <p>从模型, TensorRT 推理到实车记录与调试, 在 Jetson Orin NX 上形成完整实时视觉链路.</p>
    <span class="card-result">低照度相对 mAP +15% · 前哨站击打效率约 90%</span>
    <span class="card-link">查看问题, 贡献与结果 →</span>
  </a>
  <a class="portfolio-card portfolio-card--link" href="/projects/#ralu">
    <span class="project-tag">生成模型实验</span>
    <h3>扩散模型加速中的伪影分析</h3>
    <p>实现 VAE 重投影对照实验, 验证图像质量改善, 同时确认编解码开销会消解原有加速优势.</p>
    <span class="card-result">FID 63.718 → 47.346 · 负结果被完整保留</span>
    <span class="card-link">查看实验与边界 →</span>
  </a>
  <a class="portfolio-card portfolio-card--link" href="/projects/#fashionam">
    <span class="project-tag">多模态检索</span>
    <h3>FashionAM 多轮多模态检索</h3>
    <p>共同设计和实现检索框架, 负责 MT-Fashion 训练评估与 Open-Flamingo 基线复现.</p>
    <span class="card-result">7 类任务 · 项目整体 Avg R@5 51.01</span>
    <span class="card-link">查看职责与指标 →</span>
  </a>
</div>

<section class="profile-summary">
  <div>
    <span class="profile-period">教育背景</span>
    <strong>南方科技大学 · 计算机科学与技术本科 · 2023.09 - 至今</strong>
    <p>代表课程: 计算机视觉 98, 信息检索 97, 人工智能 94, 算法设计与分析 94.</p>
  </div>
  <div>
    <span class="profile-period">申请关注</span>
    <strong>长期项目, 稳定指导与真实系统验证</strong>
    <p>希望在硕士阶段继续研究真实世界感知, 多模态系统与高效部署.</p>
  </div>
</section>

<p class="last-updated">页面事实更新于 2026.08. 详细贡献边界与实验条件见项目页.</p>
