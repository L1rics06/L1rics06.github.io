---
title: "网络攻防技术期末复习讲义（网页版）"
description: "把桌面版《网络攻防技术 · 期末复习讲义》原样搬上了博客：攻击分类与步骤、口令与 Web 攻击、文件上传漏洞、栈溢出与提权、嗅探与欺骗，交互演示全部可用。"
date: 2026-12-20 20:00:00
tags:
  - 网络攻防
  - 网络安全
  - 复习
---

这份《网络攻防技术 · 期末复习讲义》依据课堂复习 PPT 的考试重点、官方教材《网络攻防技术》（第 2 版）与学长整理的往年考法汇总而成，覆盖从信息收集到 DNS 欺骗的完整攻击链，并附考前标红清单与答题模板。原文是单文件 HTML，含图解与交互演示，现在原样发布到博客，点开即用。

---

## 完整讲义入口

<div style="margin: 1.5rem 0; padding: 1.25rem 1.5rem; border: 2px solid #5764c6; border-radius: 12px; background: rgba(87, 100, 198, 0.06);">
  <p style="margin: 0 0 0.9rem; line-height: 1.7;">讲义以<strong>独立静态页面</strong>原样保留，脚本、样式与交互演示完整可用。下方内嵌预览仅是缩小的示意，建议在新窗口打开完整版，配合目录跳转与搜索使用体验最佳。</p>
  <a href="/post/network-attack-defense-final-review.html" target="_blank" rel="noopener" style="display: inline-block; padding: 0.6rem 1.5rem; background: #5764c6; color: #fff; border-radius: 8px; font-weight: 600; text-decoration: none;">在新窗口完整打开讲义 ↗</a>
</div>

## 内嵌预览

<iframe src="/post/network-attack-defense-final-review.html" loading="lazy" title="网络攻防技术 · 期末复习讲义（内嵌预览）" style="width: 100%; height: min(78vh, 1000px); border: 1px solid #dfe2e5; border-radius: 12px; background: #fff;"></iframe>

<p style="text-align: center; margin: 0.5rem 0 0;">预览不可用或想全屏阅读？<a href="/post/network-attack-defense-final-review.html" target="_blank" rel="noopener">点这里在新窗口打开完整讲义 ↗</a></p>

---

## 讲义内容一览

- **网络攻击的分类与步骤** — 攻击分类与一次完整攻击的通用流程
- **信息收集与网络扫描** — 踩点、扫描与目标画像
- **口令攻击与防范** — 常见口令破解手段与对应加固策略
- **Web 应用攻击** — 注入类漏洞与 Web 层典型攻击面
- **文件上传漏洞** — 上传校验绕过与马匹落地条件
- **WebShell 与木马提权** — 连接维持与权限提升路径
- **软件漏洞与栈溢出原理** — 栈帧布局、溢出成因与利用条件
- **溢出利用、ShellCode 与防御** — 从崩溃到可控执行，以及缓解措施
- **操作系统渗透与提权** — 系统层常见渗透思路
- **嗅探、TCP 攻击与 IP 欺骗** — 流量窃听与会话层攻击
- **DNS 欺骗攻击与防范** — 解析劫持原理与检测办法
- **考前速查：标红清单与答题模板** — 高频考点速记与标准答法

## 使用建议

- 复习初期按章节通读，重点看每个攻击的「原理 → 步骤 → 防范」三段式结构。
- 考前一两天直接跳到最后的考前速查，对照标红清单逐条自测。
- 讲义里的交互演示（如攻击流程动画）建议动手点一遍，比纯文字印象深得多。
