---
title: "计组期末知识点合集（网页版）"
description: "把桌面版《计算机组成与体系结构 · 期末知识点合集》原样搬上了博客：MARIE 数据通路、流水线、缓存与虚拟内存、RAID 与多核一致性，附往年题答案索引与公式速查，交互演示全部可用。"
date: 2026-12-20 20:10:00
tags:
  - 计算机组成
  - 体系结构
  - 复习
---

这份《计算机组成与体系结构 · 期末知识点合集》依据复习 PPT 十二考点、2026/往年课程课件与历年真题整理而成，从分层结构与数据表示一路讲到多核互连与嵌入式系统，并附缩写词速查、往年题答案与详解索引。原文是单文件 HTML，含图解与交互演示，现在原样发布到博客。

---

## 完整讲义入口

<div style="margin: 1.5rem 0; padding: 1.25rem 1.5rem; border: 2px solid #5764c6; border-radius: 12px; background: rgba(87, 100, 198, 0.06);">
  <p style="margin: 0 0 0.9rem; line-height: 1.7;">讲义以<strong>独立静态页面</strong>原样保留，脚本、样式与交互演示完整可用。下方内嵌预览仅是缩小的示意，建议在新窗口打开完整版，配合目录跳转与搜索使用体验最佳。</p>
  <a href="/post/computer-organization-final-review.html" target="_blank" rel="noopener" style="display: inline-block; padding: 0.6rem 1.5rem; background: #5764c6; color: #fff; border-radius: 8px; font-weight: 600; text-decoration: none;">在新窗口完整打开讲义 ↗</a>
</div>

## 内嵌预览

<iframe src="/post/computer-organization-final-review.html" loading="lazy" title="计算机组成与体系结构 · 期末知识点合集（内嵌预览）" style="width: 100%; height: min(78vh, 1000px); border: 1px solid #dfe2e5; border-radius: 12px; background: #fff;"></iframe>

<p style="text-align: center; margin: 0.5rem 0 0;">预览不可用或想全屏阅读？<a href="/post/computer-organization-final-review.html" target="_blank" rel="noopener">点这里在新窗口打开完整讲义 ↗</a></p>

---

## 讲义内容一览

- **体系结构、计算机分层与云服务** — 四层结构定义与 IaaS/PaaS/SaaS 辨析
- **数据表示与检错纠错** — 补码运算、奇偶校验、海明码与 CRC
- **CPU、总线仲裁与内存组织** — 部件互联、仲裁方式与芯片组
- **控制单元与 MARIE 数据通路** — 微操作与数据通路走线
- **MARIE 指令、汇编与程序踪迹** — 手动模拟指令执行全过程
- **指令编码、表达式与寻址** — RTN 表达式与各种寻址方式求值
- **流水线加速比与冒险** — 加速比计算、数据/控制冒险与处理
- **存储层次与缓存** — 局部性原理、映射方式与命中率计算
- **虚拟内存、页表与 TLB** — 页表 walk、TLB 命中与缺页流程
- **性能分析、I/O 与磁盘阵列** — Amdahl 定律、磁盘时延与 RAID 等级
- **系统软件、虚拟化与数据库** — OS、虚拟机与存储栈的关系
- **指令集设计与并行执行** — CISC/RISC 与指令级并行
- **多核、缓存一致性与互连** — 伪共享、一致性协议与拓扑
- **嵌入式系统与网络分层** — 嵌入式平台与协议栈对应
- **缩写词速查** — 全书缩写词集中记忆
- **往年题答案与详解索引** — 真题与详解的快速定位
- **考前速查 · 公式与易错点** — 公式卡片与高频易错点清单

## 使用建议

- 计算题（加速比、命中率、磁盘时延、海明码）对着公式速查逐个练手。
- MARIE 程序踪迹建议手动模拟一遍再对照讲义答案，考试基本是原题变体。
- 往年题索引按章节定位，最后两周刷真题效率最高。
