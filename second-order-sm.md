---
layout: article
lang: zh-CN
title: "二阶空间调制：让智能超表面的“反射图案”也携带信息"
subtitle: "国家自然科学基金青年学生基础研究项目（博士研究生）“基于多天线和智能超表面二阶空间调制的关键技术研究”科普介绍｜批准号 624B2094｜执行期 2025.01—2026.12｜项目负责人 朱旭升｜依托单位 上海交通大学"
permalink: /second-order-sm/
description: "国家自然科学基金项目（624B2094）二阶空间调制科普介绍：原理、主要发现、硬件验证与研究成果。"
---

## 研究背景：6G 需要更高的传输速率

从 1G 到 5G，移动通信的峰值速率大约每十年提高一到两个数量级。面向 2030 年的 6G 要支持全息通信、沉浸式扩展现实等新业务，学术界普遍提出了太比特每秒（Tbps）量级的峰值速率愿景。按照香农公式，提高速率的传统办法是增加带宽或提高信噪比，例如使用毫米波、太赫兹等更宽的频段，或者部署大规模天线阵列。但频谱资源有限，大规模天线又带来更高的硬件成本和功耗。因此，如何在不增加带宽和发射功率的前提下进一步提高速率，是 6G 物理层需要回答的问题之一。

<div class="duo">
  <figure>
    <img src="{{ '/assets/img/sosm/peak_rate.png' | relative_url }}" alt="各代移动通信的峰值速率" loading="lazy">
    <figcaption>(a) 各代移动通信的典型峰值速率（6G 为学术界愿景值）</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/sosm/bs_photo.jpg' | relative_url }}" alt="屋顶上的 5G 基站天线" loading="lazy">
    <figcaption>(b) 屋顶上的 5G 基站天线（图片来源见文末）</figcaption>
  </figure>
</div>
<p class="note" style="text-align:center">图 1　移动通信速率的演进与当前的基站形态</p>

## 研究现状与不足

空间调制是一种不增加带宽和功率、也能提高速率的技术。它每次只激活一根发射天线，让“激活了哪根天线”本身携带信息，因此只需要一条射频链路，硬件简单、功耗低<sup>[1, 2]</sup>。智能超表面（RIS）是另一项 6G 候选技术，它由大量低成本的可调单元组成，可以按需重塑无线信道<sup>[3]</sup>。已有研究开始把两者结合，例如利用超表面增强空间调制的接收信号，或者让超表面的反射状态承载索引信息<sup>[4]</sup>。

但现有工作大多只利用了其中一个维度：要么把超表面当作增强信号的“镜子”，信息仍由发射天线承载；要么只让超表面承载信息，发射端的天线索引没有被利用。把天线索引和超表面配置这两个维度同时用于承载信息，即二阶空间调制，此前缺少系统的研究。

## 用一个例子理解基本原理

<table>
  <tr><th>方式</th><th>信息放在哪里</th><th>例子</th></tr>
  <tr><td>传统调制</td><td>符号的幅度和相位</td><td>QPSK，每个符号 2 比特</td></tr>
  <tr><td>一阶空间调制</td><td>再加上“哪根天线在发射”</td><td>4 根天线选 1 根，再多 2 比特</td></tr>
  <tr><td>二阶空间调制</td><td>再加上“RIS 呈现哪种反射图案”</td><td>4 种图案选 1 种，再多 2 比特，合计 6 比特</td></tr>
</table>

智能超表面是一块由大量小单元组成的平板，每个单元都能调节反射信号的相位，或者在“反射”和“不反射”之间切换，可以把它理解为一面可编程的“镜子”。在二阶空间调制中，发射机按一部分比特选择发射天线（一阶信息），超表面控制器按另一部分比特选择反射图案（二阶信息），剩下的比特用传统星座调制。若传统星座有 M 个点、发射天线有 N<sub>t</sub> 根、反射图案有 L 种，每次传输的比特数为 log<sub>2</sub>(M·N<sub>t</sub>·L)。由于每次只有一根天线发射，发射机只需要一条射频链路，功耗较低。

<figure>
  <img src="{{ '/assets/img/sosm/system.png' | relative_url }}" alt="二阶空间调制系统框图" loading="lazy">
  <figcaption>图 2　二阶空间调制系统框图：发射机按比特选择天线，超表面控制器按比特选择反射图案，接收机联合检测。</figcaption>
</figure>

## 关键挑战

把两个维度叠加起来，并不是简单地相加。项目面对两个关键挑战。

**第一，两个维度会相互干扰。** 超表面的常规用法是为当前发射的天线补偿信道，把信号对准接收机。但如果它为每根天线都这样补偿，所有天线的信号到达接收机时都会落在同一个位置（图 3(a)），接收机分不清是哪根天线发的，天线索引携带的信息就被抵消了。

**第二，速率和可靠性如何折中。** 总比特数一定时，比特可以多放在天线上，也可以多放在超表面上，还要考虑超表面只有 1 到 2 比特离散相位、信道估计开销大等实际限制。速率与天线数、超表面单元数之间的变换规律，以及速率与可靠性的折中关系，就是本项目要回答的两个科学问题。

## 本项目的思路与贡献

1. 确立了二阶空间调制的共享配置原则：超表面配置只由二阶比特决定，由所有发射天线共享，从而使两个维度的信息都能被区分。
2. 提出了离散相位超表面的星座优化方法，在 2 比特相位下比直接量化节省约 5.6 dB 信噪比。
3. 提出了只依赖统计信道信息的码本传输与低复杂度检测方法，省去逐时隙的完整信道估计，有效速率约提高 65%。
4. 揭示了比特在天线和超表面两个维度之间的分配规律，并把二阶调制拓展到流态RIS。
5. 依托太赫兹RIS原型，验证了离散相位超表面支撑高速链路和码本在线切换这两项硬件前提。

## 主要发现：共享配置原则

针对第一个挑战，项目发现超表面不能像常规用法那样替每根天线“补偿”信道。图 3 的仿真直观地说明了这一点：若超表面为每根天线分别补偿，四根天线的接收信号重叠在一起，若各天线共享同一套配置，四根天线的信号就自然分开了。

<figure>
  <img src="{{ '/assets/img/sosm/challenge.png' | relative_url }}" alt="两种超表面配置下的接收星座" loading="lazy">
  <figcaption>图 3　4 根发射天线、64 单元超表面、信噪比 10 dB 时的接收信号仿真：(a) 超表面为每根天线分别补偿信道，四根天线的信号重叠，(b) 各天线共享同一套配置，四根天线的信号彼此分开。</figcaption>
</figure>

因此，项目提出了“共享配置原则”：超表面的配置只由二阶比特决定，所有发射天线共享同一套配置，天线之间靠各自信道的天然差异来区分。按照这一原则，二阶信息可以直观理解为“超表面上有多大一块处于反射状态”，例如图 4 中的内层码字只有中心区域反射，外层码字整块反射。在 100 个单元、4 比特的仿真设置下，这一设计在误比特率 10<sup>−3</sup> 处比同样 4 比特的 16 天线一阶方案节省约 4.7 dB 信噪比。

<figure>
  <img src="{{ '/assets/img/sosm/nested.png' | relative_url }}" alt="两个二阶码字的反射图案" style="max-width:520px" loading="lazy">
  <figcaption>图 4　两个二阶码字的反射图案（黑色为反射单元）：(a) 内层码字，(b) 外层码字。</figcaption>
</figure>

## 面向实际硬件的两个方案

**离散相位下的星座优化。** 实际的超表面单元通常只有 2 档或 4 档相位（1 比特或 2 比特）。如果把理想的连续相位直接“四舍五入”，接收端的星座点会挤在一起，容易判错。项目先量化，再逐个单元微调，每一步都把挨得最近的两个星座点拉开一些。在 2 比特相位下，这一方法比直接量化节省约 5.6 dB 信噪比，一般不超过 4 轮扫描就能收敛。

<figure>
  <img src="{{ '/assets/img/sosm/discrete_const.png' | relative_url }}" alt="直接量化与优化后的星座对比" style="max-width:520px" loading="lazy">
  <figcaption>图 5　2 比特相位下的接收星座：(a) 直接量化时星座点重叠，(b) 优化后星座点拉开。</figcaption>
</figure>

**只用统计信道信息的码本。** 每个时隙都完整测量一次信道，开销很大，会抵消超表面带来的增益。在视距较强的场景，信道主要由几何位置决定。项目按几何关系安排发射天线阵列的朝向，让各天线的信号相位均匀错开，再只用视距信息设计一套固定码本，接收端先判断信号落在哪个幅度环上，再判断相位。每次传输 4 到 7 比特时，这一方案比 16 天线一阶方案节省约 1.3 到 8.0 dB 信噪比。由于省去了逐时隙的完整信道估计，相干时间为 2000 个符号时，有效速率约为 3.97 bit/s/Hz，而需要完整信道信息的方案约为 2.40 bit/s/Hz。

<figure>
  <img src="{{ '/assets/img/sosm/codebook_snr.png' | relative_url }}" alt="统计码本方案所需信噪比" style="max-width:520px" loading="lazy">
  <figcaption>图 6　误比特率 10<sup>−3</sup> 处所需信噪比随每次传输比特数的变化。</figcaption>
</figure>

## 比特放在天线上，还是放在超表面上

总比特数一定时，可以多用几根天线，也可以多用几种反射图案。天线越多，各天线信道之间的差别越有限，星座点越挤。超表面图案越多、单元越多，可以实现的星座点越分散。仿真表明，在散射丰富的信道中，把更多比特放在超表面上通常更可靠：每次传输 4 比特时，从“16 根天线 × 1 种图案”改为“2 根天线 × 8 种图案”，所需信噪比由约 −3.7 dB 降到约 −14.1 dB。在视距较强的信道中，最佳分配还取决于超表面规模和导频开销。

<figure>
  <img src="{{ '/assets/img/sosm/split_ber.png' | relative_url }}" alt="不同比特划分的误比特率" style="max-width:520px" loading="lazy">
  <figcaption>图 7　每次传输 4 比特时，不同“天线数 × 图案数”划分的误比特率（100 单元超表面，瑞利信道）。</figcaption>
</figure>

## 拓展：流态RIS

流态RIS（流态智能超表面）可以在固定口径内密集布置大量可选单元，并灵活选择其中一部分参与反射，为二阶调制提供了更多可区分的反射状态。项目把二阶空间调制拓展到流态RIS，并在 IEEE Communications Magazine 上系统介绍了流态RIS使能的索引调制。

<figure>
  <img src="{{ '/assets/img/sosm/fris.png' | relative_url }}" alt="流态RIS辅助二阶空间调制框架" loading="lazy">
  <figcaption>图 8　流态RIS辅助的二阶空间调制框架（IEEE Ucom 2026）。</figcaption>
</figure>

## 硬件可行性验证

二阶调制要求超表面采用离散相位，并能按码本切换反射配置。为检验这两项硬件前提，项目依托导师团队在国家重点研发计划项目“太赫兹智能超表面通信系统关键技术与验证”（2023YFB2905000）中联合清华大学和中兴通讯研制的太赫兹RIS系统原型开展了验证。原型包括双极化太赫兹收发样机各 1 套和 2 块 2 比特超表面，于 2026 年 8 月 21 日由中国泰尔实验室完成第三方检测（报告编号 26B01X008662）。

<div class="duo">
  <figure>
    <img src="{{ '/assets/img/sosm/thz_scene.jpg' | relative_url }}" alt="太赫兹RIS原型测试场景" loading="lazy">
    <figcaption>测试场景</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/sosm/thz_ris.jpg' | relative_url }}" alt="2比特太赫兹超表面" loading="lazy">
    <figcaption>2 比特太赫兹超表面</figcaption>
  </figure>
</div>

<table>
  <tr><th>检测项目</th><th>实测结果</th><th>指标要求</th></tr>
  <tr><td>载波频率</td><td>210.5 GHz</td><td>&gt; 200 GHz</td></tr>
  <tr><td>实时传输速率（64-QAM）</td><td>11.06 Gbps</td><td>≥ 10 Gbps</td></tr>
  <tr><td>频谱效率</td><td>7.28 bps/Hz</td><td>≥ 5 bps/Hz</td></tr>
</table>

转动超表面面板改变入射和出射角度后，链路中断，重新配置超表面码本后，速率恢复到 11.06 Gbps。这说明 2 比特超表面能够支撑高速实时链路，码本也可以按需在线切换。

为了把实测数据和理论对照，项目从测试软件记录的信号与噪声功率中读出了 7 个角度下的信噪比（图 9）。实测平均信噪比约 23 dB，在接近对称反射时最高，变化趋势与“接收功率正比于入射角余弦乘出射角余弦”的反射模型一致，但实测起伏（约 3.4 dB）比模型预测（约 0.6 dB）大。按 23 dB 信噪比计算，双极化两路的香农上限约为 15.3 bps/Hz，实测 7.28 bps/Hz 约为该上限的一半。

<figure>
  <img src="{{ '/assets/img/sosm/thz_theory.png' | relative_url }}" alt="实测结果与理论对比" loading="lazy">
  <figcaption>图 9　太赫兹RIS原型的实测结果与理论对比：(a) 信噪比随超表面角度的变化，(b) 实测频谱效率与理论上限。</figcaption>
</figure>

<p class="note">说明：这次检测验证的是超表面码本控制下的波束重定向，尚未测试由反射图案承载信息的二阶调制本身，端到端实测是后续工作。图 9 的信噪比由测试软件截图读取，误差约 ±0.5 dB。</p>

## 价值与意义

在科学上，共享配置原则说明了二阶空间调制中天线索引与超表面配置之间的耦合关系，为这一方向的后续设计划定了可行范围。在应用上，二阶空间调制只需一条射频链路，超表面单元成本低、几乎不耗电，离散相位优化和统计信道码本又直接面向实际硬件、降低了导频开销，因此适合物联网终端、室内覆盖增强等对功耗和成本敏感的 6G 场景。流态RIS二阶调制则为可重构表面上的索引调制提供了新的自由度。

## 主要成果

项目共发表和录用标注本项目资助、且与研究内容相关的期刊论文 10 篇、会议论文 4 篇，申请发明专利 2 项。

<ol class="refs">
  <li>X. Zhu, Q. Wu, and W. Chen, “Transmissive RIS transmitter enabled spatial modulation MIMO systems,” <i>IEEE J. Sel. Areas Commun.</i>, vol. 43, no. 3, pp. 899–911, Mar. 2025.</li>
  <li>X. Zhu, Q. Wu, W. Chen, Z. Zhang, X. Bai, and X. Guan, “Towards spatial scattering modulation: Detector design and error probability analysis,” <i>IEEE Trans. Wireless Commun.</i>, vol. 24, no. 10, pp. 8520–8534, Oct. 2025.</li>
  <li>X. Zhu, Q. Wu, W. Chen, Y. Liu, M. Jian, and D. B. da Costa, “Spatial scattering shift keying for mmWave MIMO systems,” <i>IEEE Trans. Commun.</i>, vol. 73, no. 12, pp. 15337–15351, Dec. 2025.</li>
  <li>X. Zhu, Q. Wu, W. Chen, X. He, L. Xu, Y. Zhang, and R. Liu, “Discrete reflecting beamforming optimization for RIS enhanced space shift keying MIMO systems,” <i>IEEE Wireless Commun. Lett.</i>, vol. 14, no. 8, pp. 2471–2475, Aug. 2025.</li>
  <li>X. Zhu, Q. Wu, W. Chen, Y. Zhou, Y. Hou, R. Liu, and M. Jian, “Hybrid IRS and relay network for enhanced wireless communication: Analysis and optimization,” <i>China Commun.</i>, vol. 22, no. 11, pp. 17–27, Nov. 2025.</li>
  <li>W. Fang, W. Chen, Q. Wu, X. Zhu, Q. Wu, and N. Cheng, “Channel characterization of IRS-assisted resonant beam communication systems,” <i>IEEE Trans. Commun.</i>, vol. 73, no. 9, pp. 7381–7397, Sep. 2025.</li>
  <li>Z. Jiang, Y. Zhou, X. Zhu, W. Chen, and K.-K. Wong, “Joint optimization for multi-user transmissive RIS-MIMO systems,” <i>IEEE Trans. Veh. Technol.</i>, vol. 75, no. 9, pp. 22095–22100, Sep. 2026.</li>
  <li>X. Zhu, K.-K. Wong, B. Tang, W. Chen, and C.-B. Chae, “Fluid reconfigurable intelligent surface (FRIS) enabling secure wireless communications,” <i>IEEE Wireless Commun. Lett.</i>, vol. 15, pp. 2408–2412, 2026.</li>
  <li>X. Zhu, K.-K. Wong, H. Xu, H. Xiao, H. Hong, H. Shin, and Y. Zhang, “Fluid antenna systems: A geometric approach to error probability and fundamental limits,” <i>IEEE Trans. Wireless Commun.</i>, vol. 25, pp. 17195–17209, 2026.</li>
  <li>X. Zhu, K.-K. Wong, S. Xu, H. Xu, W. Chen, and H. Shin, “Fluid RIS (FRIS)-enabled index modulation: Principles, practical design, and prospects,” <i>IEEE Commun. Mag.</i>, accepted, 2026.</li>
  <li>X. Zhu, Q. Wu, W. Chen, and Y. Zhou, “Rethinking the detectors design of spatial scattering modulation for mmWave MIMO systems,” in <i>Proc. IEEE VTC2025-Spring</i>, Oslo, Norway, Jun. 2025.</li>
  <li>Z. Jiang, X. Zhu, Q. Wu, and W. Chen, “Detector design and ABEP analysis for spatial scattering shift keying in mmWave systems,” in <i>Proc. IEEE/CIC ICCC</i>, Shanghai, China, Aug. 2025.</li>
  <li>X. Zhu, K.-K. Wong, C. Rao, J. Sang, H. Hong, and H. Xu, “Fluid reconfigurable intelligent surface-aided second-order spatial modulation,” in <i>Proc. IEEE Ucom</i>, 2026 (accepted).</li>
  <li>X. Zhu, K.-K. Wong, H. Hong, J. Sang, K. Meng, and S. Zhang, “Port selection for spatial modulation with fluid antenna systems,” in <i>Proc. IEEE GLOBECOM</i>, 2026 (accepted).</li>
  <li>朱旭升、武庆庆、陈文，基于智能超表面的二阶空间调制传输系统及方法，发明专利，申请号 202612029291.2，2026 年 12 月 14 日受理。</li>
  <li>朱旭升、武庆庆、陈文，基于统计信道信息的智能超表面二阶空间调制码本传输系统及方法，发明专利，申请号 202612029307.X，2026 年 12 月 14 日受理。</li>
</ol>

<p class="note">致谢：本项目由国家自然科学基金青年学生基础研究项目（博士研究生）资助（批准号 624B2094）。感谢导师武庆庆教授、陈文教授的指导，感谢伦敦大学学院 Kai-Kit Wong 教授团队在流态RIS方向的合作。</p>

<p class="note">背景参考文献：<br>
[1] R. Y. Mesleh, H. Haas, S. Sinanović, C. W. Ahn, and S. Yun, “Spatial modulation,” <i>IEEE Trans. Veh. Technol.</i>, vol. 57, no. 4, pp. 2228–2241, Jul. 2008.<br>
[2] J. Jeganathan, A. Ghrayeb, L. Szczecinski, and A. Ceron, “Space shift keying modulation for MIMO channels,” <i>IEEE Trans. Wireless Commun.</i>, vol. 8, no. 7, pp. 3692–3703, Jul. 2009.<br>
[3] Q. Wu and R. Zhang, “Intelligent reflecting surface enhanced wireless network via joint active and passive beamforming,” <i>IEEE Trans. Wireless Commun.</i>, vol. 18, no. 11, pp. 5394–5409, Nov. 2019.<br>
[4] E. Basar, “Reconfigurable intelligent surface-based index modulation: A new beyond MIMO paradigm for 6G,” <i>IEEE Trans. Commun.</i>, vol. 68, no. 5, pp. 3187–3196, May 2020.</p>

<p class="note">图片来源：图 1(b) 为 Yumikember 拍摄的 “Antennes 5G o2 Munich”，经 Wikimedia Commons 以 CC BY-SA 4.0 许可发布（<a href="https://commons.wikimedia.org/wiki/File:Antennes_5G_o2_Munich.jpg">原图</a>）。其余图片为本项目的仿真结果、论文与专利附图，以及太赫兹RIS原型的测试照片。</p>
