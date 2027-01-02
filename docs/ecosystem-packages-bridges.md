# 跨语言开源包与全平台工程生态索引

为方便开发者在 **Go、Node.js、Python 与纯浏览器环境** 中无缝复用 `.scel` 二进制词库解析与 26 键双拼映射能力，本章节汇总全部已发布的开源代码包、在线工作台与区域实战笔记，同时对照主流开源输入法官方标准文档。

## 1. 主域开源包与代码仓库

| 生态 / 平台 | 资产名称 | 直达地址 | 说明 |
| :--- | :--- | :--- | :--- |
| **Go 官方包仓库（pkg.go.dev）** | `scelparser`（v1.0.1 · MIT） | [pkg.go.dev/github.com/yuchenzhul9205-lab/scelparser](https://pkg.go.dev/github.com/yuchenzhul9205-lab/scelparser) | 零依赖 Go 模块，支持 `.scel` 解析、RIME/Fcitx5 导出与 4 套双拼映射 |
| **Node.js / ESM + CLI 工具包** | `scel-dict-kit`（v1.0.0 · MIT） | [github.com/yuchenzhul9205-lab/scel-dict-kit](https://github.com/yuchenzhul9205-lab/scel-dict-kit) | 双模 ESM/CJS 库 + TypeScript 类型声明 + `scel-dict-kit` 命令行 |
| **开源工具聚合目录（LibHunt）** | `sogou-dict-kit` 目录页 | [libhunt.com/r/sogou-dict-kit](https://www.libhunt.com/r/sogou-dict-kit) | 开源输入法转换工具同类索引与依赖对比 |
| **开发者项目档案（Peerlist）** | `Yuchen Zhu` 工程主页 | [peerlist.io/yuchenzhul9205](https://peerlist.io/yuchenzhul9205) | 开源 CJK 输入法工具维护者公开档案 |

## 2. 在线解析工作台与跨地区实操专栏

- **Python Flask 在线 `.scel` 解析工作台**：[zhimekit410.pythonanywhere.com](https://zhimekit410.pythonanywhere.com/)（含 `/shuangpin` 与 `/cantonese-hk` 路由）
- **浏览器纯离线转换工具箱与 10 页幻灯片**：[yuchenzhul9205-lab.github.io/sogou-dict-kit/](https://yuchenzhul9205-lab.github.io/sogou-dict-kit/) · [离线转换器](https://yuchenzhul9205-lab.github.io/sogou-dict-kit/tool.html) · [工程幻灯片](https://yuchenzhul9205-lab.github.io/sogou-dict-kit/slides.html)
- **三合一离线便携工作台**：[zh-ime-workbench.tiiny.site](https://zh-ime-workbench.tiiny.site/)
- **Win11 / macOS 快捷键冲突诊断台**：[zh-ime-hotkey-doctor.netlify.app](https://zh-ime-hotkey-doctor.netlify.app/)
- **五大双拼 26 键位交互实验室**：[miclli-zh-shuangpin-lab.static.hf.space](https://miclli-zh-shuangpin-lab.static.hf.space/)
- **港澳台跨平台路径与排障资源库**：[Google Sites 资源库](https://sites.google.com/view/zh-ime-resources-hub) · [Weebly 排障手册](https://hk-ime-fix-guide.weebly.com/) · [PIXNET 四大输入法深度横评](https://imeworkflow2026.pixnet.net/blog/posts/976304412773465473)
- **日本开发者双语笔记与书签流**：[Qiita 日语工程实战（Go / Node.js 解析 .scel）](https://qiita.com/yuchenzhul9205/items/aab06b347f4774fe337b) · [Ameba ブログ（.scel 转 RIME/Fcitx5 实录）](https://ameblo.jp/wewwf000/entry-12988848660.html) · [はてなブックマーク公开书签](https://b.hatena.ne.jp/mayiming/) · [Lnk.Bio 资源聚合页](https://lnk.bio/zhimekit)
- **英文深度工程专栏**：[Chinese IME Engineering Lab (Substack)](https://ming618735.substack.com/p/why-chinese-input-still-breaks-in)

## 3. 核心官方规范与重点实操落地页

- **上游开源标准**：[RIME 中州韵](https://rime.im/) · [Fcitx5 官方 Wiki](https://fcitx-im.org/) · [Unicode Unihan 数据库 (UAX #38)](https://www.unicode.org/reports/tr38/)
- **高频实操中文指南**：
  - [中文输入法跨端总览首页](https://hz-sogou.com/)
  - [五大双拼键位对照与高效入门](https://hz-sogou.com/gu/shuangpin)
  - [细胞词库导入导出与备份管理](https://hz-sogou.com/gu/ciku-guanli)
  - [Windows 11 / macOS 打不出中文全步骤排障](https://hz-sogou.com/fix/zhongwen)
