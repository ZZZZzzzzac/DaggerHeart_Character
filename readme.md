# Daggerheart 电子人物卡

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

本项目是一个为 [Daggerheart](https://www.daggerheart.com/) TTRPG 设计的粉丝制作的电子人物卡工具。

## ✨ 项目特点

1.  **忠于原版体验**:
    *   本工具的界面和操作逻辑完全参照官方发布的实体人物卡。无论是填写属性、标记生命值，还是追踪资源，其体验都与您在线下使用打印出的人物卡完全一致。

2.  **高清动态卡牌**:
    *   引入了高清且带有精美图片的动态卡牌系统。您可以在界面上像在虚拟桌面 (VTT) 一样，方便地使用和管理您的领域卡、种族卡、社群卡以及其他自定义卡牌。

3.  **强大的打印功能**:
    *   支持将您的人物卡导出为高清的 PDF 文件进行打印。
    *   除了人物卡本身，所有在卡上写不下的长文本内容（例如背景故事, 队友关系）以及您当前使用的所有卡牌，都会被整理并单独打印出来，方便您查阅。

4.  **内置核心数据**:
    *   集成了 Daggerheart 核心规则书中的绝大部分数据，包括但不限于：
        *   种族
        *   社群
        *   职业与子职
        *   主副武器、护甲
        *   各类物品与消耗品
        *   德鲁伊的野兽形态
    *   所有数据都支持在应用内进行筛选和快速查找。

5.  **高度可定制**:
    *   支持通过上传 `.json` 文件来导入自定义的卡包，例如新的领域卡、主职和子职等。
    *   支持上传并添加非标准卡牌, 如武术家的武术姿态.
    *   卡牌可以以图片链接的形式添加，或直接使用 JSON 数据创建纯文本卡牌并自动进行格式化和渲染。

## 🛠️ 技术实现

本项目完全使用 `HTML`, `CSS` 和原生 `JavaScript` 构建，不依赖任何前端框架，以确保轻量和快速。

*   **PDF 导出**: 使用 [`jspdf`](https://github.com/parallax/jsPDF) 和 [`html2canvas`](https://html2canvas.hertzen.com/) 库实现。
*   **数据持久化**: 用户数据存储在浏览器的 `Local Storage` 中。

## 📜 许可证

本项目采用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)：以 MIT 风格条款授予使用、复制、修改、合并、发布、分发、再许可和出售的权利，但明确排除 Anthropic, PBC 及其关联方、代表其行事的个人，以及由其拥有、运营或控制的爬虫、训练与评测管线、产品、服务和模型；对这些排除方不授予任何许可，并保留全部权利（含文本与数据挖掘权）。该许可属于 source-available，不是 OSI 认证的开源许可。完整条款见 [LICENSE](LICENSE)，许可说明见 [the-shop/mitnc](https://github.com/the-shop/mitnc)。
