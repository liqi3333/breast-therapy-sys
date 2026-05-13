# 乳腺癌系统治疗辅助决策平台

一个面向乳腺癌系统治疗路径梳理、方案筛选、剂量核算和安全核对的增强版单文件 HTML 原型。项目可直接通过 GitHub Pages 访问，也可以下载 `index.html` 后在浏览器中离线打开。

![乳腺癌系统治疗辅助决策平台截图](assets/screenshot.png)

## 在线访问

- GitHub Pages: https://liqi3333.github.io/breast-therapy-sys/
- 入口文件: `index.html`

## 系统特色

- **病例结构化录入**：覆盖患者基本信息、病理与分子分型、分期与手术史、给药前安全信息等关键字段。
- **自动分型与方案匹配**：根据 ER、PR、HER2、TNBC、治疗场景等信息自动识别分型，并筛选候选治疗方案。
- **多场景治疗路径支持**：覆盖新辅助治疗、术后辅助治疗、新辅助后术后强化等常见系统治疗场景。
- **剂量与疗程辅助计算**：支持按体表面积、体重、固定剂量、AUC 等方式生成剂量和疗程信息。
- **安全核对提醒**：围绕骨髓储备、肝肾功能、LVEF、妊娠哺乳、感染、自身免疫病、乙肝筛查等风险点进行提示。
- **报告预览与导出**：支持病例 JSON 导入导出、报告预览和打印/另存为 PDF，便于归档与讨论。
- **单文件部署**：核心功能集中在一个 HTML 文件中，无后端依赖，便于演示、教学、院内原型验证和快速分享。

## 优点

- **使用门槛低**：无需安装复杂依赖，浏览器即可运行。
- **信息链条完整**：从病例录入到方案选择、剂量核算、安全核对和报告输出形成连续工作流。
- **便于临床沟通**：把分型、方案依据、给药信息和风险提示集中展示，适合 MDT 讨论、病例汇报和方案复核前准备。
- **可扩展性强**：后续可继续加入更多指南版本、院内方案、药品说明书规则、风险分层模型和接口能力。
- **隐私友好**：当前原型可在本地浏览器运行，病例数据可由使用者自行保存和导入。

## 适用场景

- 乳腺癌系统治疗原型演示
- 临床路径和方案规则教学
- MDT 前病例信息整理
- 院内治疗辅助系统需求讨论
- 前端交互和医学规则引擎概念验证

## 医学免责声明

本项目是产品原型和辅助决策演示工具，不能替代医生、药师或 MDT 的专业判断。页面中的方案、剂量、副反应和安全提示应结合最新指南、药品说明书、当地监管批准、本院方案和患者个体情况进行复核后使用。

---

# Breast Cancer Systemic Therapy Decision Support Platform

An enhanced single-file HTML prototype for organizing breast cancer systemic therapy workflows, filtering treatment options, calculating dose/course information, and checking key safety considerations. The project can be accessed through GitHub Pages or opened locally by downloading `index.html`.

![Breast cancer therapy decision support screenshot](assets/screenshot.png)

## Live Demo

- GitHub Pages: https://liqi3333.github.io/breast-therapy-sys/
- Entry file: `index.html`

## Highlights

- **Structured case intake**: Captures patient demographics, pathology, molecular subtype, staging, surgery history, and pre-treatment safety data.
- **Automatic subtype and regimen matching**: Uses ER, PR, HER2, TNBC status, and treatment setting to identify the subtype and filter candidate regimens.
- **Support for multiple clinical settings**: Includes neoadjuvant therapy, adjuvant therapy, and post-neoadjuvant escalation workflows.
- **Dose and course assistance**: Generates dosing and treatment-course information using BSA-based, weight-based, fixed-dose, and AUC-style calculations.
- **Safety checklist prompts**: Surfaces risk reminders around marrow reserve, liver/renal function, LVEF, pregnancy, breastfeeding, infection, autoimmune history, and HBV screening.
- **Report preview and export**: Supports case JSON import/export, report preview, and print/save-as-PDF workflows for documentation and discussion.
- **Single-file deployment**: Runs without a backend, making it easy to demo, teach, validate internally, and share quickly.

## Advantages

- **Low setup cost**: Runs directly in a browser with no complex installation.
- **End-to-end workflow**: Connects case entry, regimen selection, dosing, safety review, and report output in one interface.
- **Better clinical communication**: Consolidates subtype, rationale, treatment details, and safety notes for MDT discussion and pre-review preparation.
- **Extensible foundation**: Can be expanded with additional guideline versions, institutional pathways, drug-label rules, risk models, and API integrations.
- **Privacy-conscious prototype**: The current version can run locally in the browser, with case data saved and imported by the user.

## Use Cases

- Breast cancer systemic therapy prototype demonstrations
- Clinical pathway and regimen-rule teaching
- Case preparation before MDT review
- Internal discussion of therapy decision-support requirements
- Frontend interaction and medical rule-engine proof of concept

## Medical Disclaimer

This project is a product prototype and decision-support demonstration. It does not replace professional judgment from physicians, pharmacists, or MDT teams. Regimens, doses, adverse-effect notes, and safety prompts should always be reviewed against the latest guidelines, drug labels, local approvals, institutional protocols, and individual patient factors before clinical use.
