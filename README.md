# 乳腺癌系统治疗辅助决策平台

当前版本：**v4.0.0 临床安全审计版（2026 安全与证据升级版）**

一个面向乳腺癌系统治疗路径梳理、方案筛选、剂量核算、安全门槛和证据审计的单文件 HTML 原型。项目可直接通过 GitHub Pages 访问，也可以下载 `index.html` 后在浏览器中离线打开。

![乳腺癌系统治疗辅助决策平台截图](assets/screenshot.png)

## 在线访问

- GitHub Pages: https://liqi3333.github.io/breast-therapy-sys/
- 入口文件: `index.html`
- 极简单页版: https://liqi3333.github.io/breast-therapy-sys/乳腺癌系统治疗辅助决策极简单页版.html （文件 `乳腺癌系统治疗辅助决策极简单页版.html`，单页内完成方案推荐与药物配置、实时剂量与疗程表、一键复制方案总结）
- 最新发布: https://github.com/liqi3333/breast-therapy-sys/releases/latest

## v4.0.0 更新重点

- **视觉与交互全面升级**：重建零依赖设计系统，统一渐变背景、版本徽章、卡片层级、阴影与过渡动效。
- **红绿灯安全门禁条**：顶部门禁状态条实时显示门禁"通过/锁定"，配合红黄灯安全评估同步提示。
- **顶部告警区与标签徽章**：高危提示集中置顶展示，导航标签附带门禁/安全状态徽章并随表单实时更新。
- **剂量与疗程总结一键复制**：已选方案的具体剂量与疗程计算结果可一键复制，便于粘贴到病历或讨论材料。
- **给药前核对清单实时联动**：核对清单根据表单录入数据实时生成，减少人工遗漏。
- **药物级人工复核要点动态生成**：按所选药物自动生成剂量、禁忌、监测、预处理和替代选择等复核要点。
- **防误操作与操作反馈**：新增重置确认弹窗和 Toast 操作提示，交互反馈更清晰。
- **保存到本机 / 读取保存**：病例数据可保存到浏览器本机并随时读取，另有 JSON 导入导出和报告打印。
- **规则证据审计矩阵**：保留并强化证据来源、适用地区、标签内/标签外、审核人和生效日期等审计维度。

## v3.0.0 更新重点（历史版本）

- **临床安全审计版界面**：首页、导航、统计区和报告区更新为 Clinical Safety & Evidence Audit 版本。
- **版本化证据框架**：增加证据来源、适用地区、标签内/标签外、审核人和生效日期等审计维度。
- **强制安全门槛**：新增治疗前门禁逻辑，把骨髓储备、肝肾功能、LVEF、妊娠哺乳、感染、自身免疫病、HBV 等风险点前置提示。
- **药物级复核要点**：强化具体药物的剂量、禁忌、监测、预处理和替代选择说明。
- **关键逻辑修正**：补充 DPYD/DPD、PD-L1、区域监管适用性和标签内外使用等判断提示。
- **双确认状态**：增加医生/药师确认状态，方便在 MDT、方案复核和用药审核流程中留痕。

## 版本历史

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| v4.0.0 | 2026-12-21 | 2026 安全与证据升级版：视觉交互升级、红绿灯门禁条、一键复制剂量总结、实时核对清单等 |
| v3.0.0 | 2026-05-16 | 临床安全审计版：版本化证据框架、强制安全门槛、药物级复核、双确认状态 |

## 系统特色

- **病例结构化录入**：覆盖患者基本信息、病理与分子分型、分期与手术史、给药前安全信息等关键字段。
- **自动分型与方案匹配**：根据 ER、PR、HER2、TNBC、治疗场景等信息自动识别分型，并筛选候选治疗方案。
- **多场景治疗路径支持**：覆盖新辅助治疗、术后辅助治疗、新辅助后术后强化等常见系统治疗场景。
- **剂量与疗程辅助计算**：支持按体表面积、体重、固定剂量、AUC 等方式生成剂量和疗程信息。
- **安全核对与审计提示**：围绕治疗前门禁、药物复核、证据版本、监管适用性和双确认状态进行提示。
- **报告预览与导出**：支持病例 JSON 导入导出、报告预览和打印/另存为 PDF，便于归档与讨论。
- **单文件部署**：核心功能集中在一个 HTML 文件中，无后端依赖，便于演示、教学、院内原型验证和快速分享。

## 优点

- **使用门槛低**：无需安装复杂依赖，浏览器即可运行。
- **信息链条完整**：从病例录入到方案选择、剂量核算、安全核对、证据审计和报告输出形成连续工作流。
- **便于临床沟通**：把分型、方案依据、给药信息、风险提示和复核状态集中展示，适合 MDT 讨论、病例汇报和方案复核前准备。
- **可扩展性强**：后续可继续加入更多指南版本、院内方案、药品说明书规则、风险分层模型、审计日志和接口能力。
- **隐私友好**：当前原型可在本地浏览器运行，病例数据可由使用者自行保存和导入。

## 适用场景

- 乳腺癌系统治疗原型演示
- 临床路径、方案规则和安全门槛教学
- MDT 前病例信息整理
- 院内治疗辅助系统需求讨论
- 医生/药师方案复核流程原型验证
- 前端交互和医学规则引擎概念验证

## 医学免责声明

本项目是产品原型和辅助决策演示工具，不能替代医生、药师或 MDT 的专业判断。页面中的方案、剂量、副反应、安全提示、证据等级和标签内外判断应结合最新指南、药品说明书、当地监管批准、本院方案和患者个体情况进行复核后使用。

---

# Breast Cancer Systemic Therapy Decision Support Platform

Current version: **v4.0.0 Clinical Safety Audit Edition (2026 Safety & Evidence Upgrade)**

A single-file HTML prototype for organizing breast cancer systemic therapy workflows, filtering treatment options, calculating dose/course information, enforcing pre-treatment safety gates, and auditing evidence references. The project can be accessed through GitHub Pages or opened locally by downloading `index.html`.

![Breast cancer therapy decision support screenshot](assets/screenshot.png)

## Live Demo

- GitHub Pages: https://liqi3333.github.io/breast-therapy-sys/
- Entry file: `index.html`
- Lite single-page edition: https://liqi3333.github.io/breast-therapy-sys/乳腺癌系统治疗辅助决策极简单页版.html (file `乳腺癌系统治疗辅助决策极简单页版.html`: regimen recommendation and drug configuration, live dose/course table, and one-click summary copy on a single page)
- Latest release: https://github.com/liqi3333/breast-therapy-sys/releases/latest

## v4.0.0 Highlights

- **Visual and interaction overhaul**: Rebuilt the zero-dependency design system with gradient backgrounds, a version badge, unified card hierarchy, shadows, and transitions.
- **Traffic-light safety gate strip**: A top gate bar shows live "pass/locked" gate status alongside red/amber safety assessments.
- **Top alerts and tab badges**: High-risk prompts are pinned to the top, and navigation tabs carry gate/safety badges that update with the form.
- **One-click dose summary copy**: Dose and course calculations for selected regimens can be copied in one click for charts or discussion documents.
- **Live pre-administration checklist**: The checklist is generated in real time from form input to reduce manual oversights.
- **Dynamic drug-level review notes**: Dosing, contraindication, monitoring, premedication, and substitution notes are generated from the selected drugs.
- **Safer actions with feedback**: Adds a reset confirmation dialog and toast notifications for clearer interaction feedback.
- **Save/load on this device**: Case data can be saved to and restored from the local browser, alongside JSON import/export and report printing.
- **Rule evidence audit matrix**: Keeps and strengthens audit dimensions for evidence source, applicable region, on-label/off-label status, reviewer, and effective date.

## v3.0.0 Highlights (previous release)

- **Clinical safety audit UI**: Updates the landing area, navigation, status cards, and report workflow for the audit edition.
- **Versioned evidence framework**: Adds audit dimensions for evidence source, applicable region, on-label/off-label status, reviewer, and effective date.
- **Mandatory safety gates**: Brings marrow reserve, liver/renal function, LVEF, pregnancy/breastfeeding, infection, autoimmune history, and HBV checks into pre-treatment gating.
- **Drug-level review notes**: Strengthens dosing, contraindication, monitoring, premedication, and substitution details for individual drugs.
- **Logic corrections**: Adds prompts for DPYD/DPD, PD-L1, regional regulatory fit, and on-label/off-label interpretation.
- **Dual confirmation status**: Adds physician/pharmacist confirmation states for MDT discussion, regimen review, and medication audit workflows.

## Version History

| Version | Date | Notes |
| --- | --- | --- |
| v4.0.0 | 2026-12-21 | 2026 safety & evidence upgrade: visual/interaction overhaul, traffic-light gate strip, one-click dose summary, live checklist |
| v3.0.0 | 2026-05-16 | Clinical safety audit edition: versioned evidence framework, mandatory safety gates, drug-level review notes, dual confirmation |

## Highlights

- **Structured case intake**: Captures patient demographics, pathology, molecular subtype, staging, surgery history, and pre-treatment safety data.
- **Automatic subtype and regimen matching**: Uses ER, PR, HER2, TNBC status, and treatment setting to identify the subtype and filter candidate regimens.
- **Support for multiple clinical settings**: Includes neoadjuvant therapy, adjuvant therapy, and post-neoadjuvant escalation workflows.
- **Dose and course assistance**: Generates dosing and treatment-course information using BSA-based, weight-based, fixed-dose, and AUC-style calculations.
- **Safety and audit prompts**: Surfaces treatment gates, drug review points, evidence versioning, regulatory fit, and dual confirmation status.
- **Report preview and export**: Supports case JSON import/export, report preview, and print/save-as-PDF workflows for documentation and discussion.
- **Single-file deployment**: Runs without a backend, making it easy to demo, teach, validate internally, and share quickly.

## Advantages

- **Low setup cost**: Runs directly in a browser with no complex installation.
- **End-to-end workflow**: Connects case entry, regimen selection, dosing, safety review, evidence audit, and report output in one interface.
- **Better clinical communication**: Consolidates subtype, rationale, treatment details, safety notes, and confirmation status for MDT discussion and pre-review preparation.
- **Extensible foundation**: Can be expanded with additional guideline versions, institutional pathways, drug-label rules, risk models, audit logs, and API integrations.
- **Privacy-conscious prototype**: The current version can run locally in the browser, with case data saved and imported by the user.

## Use Cases

- Breast cancer systemic therapy prototype demonstrations
- Clinical pathway, regimen-rule, and safety-gate teaching
- Case preparation before MDT review
- Internal discussion of therapy decision-support requirements
- Physician/pharmacist regimen-review workflow prototyping
- Frontend interaction and medical rule-engine proof of concept

## Medical Disclaimer

This project is a product prototype and decision-support demonstration. It does not replace professional judgment from physicians, pharmacists, or MDT teams. Regimens, doses, adverse-effect notes, safety prompts, evidence grading, and on-label/off-label interpretation should always be reviewed against the latest guidelines, drug labels, local approvals, institutional protocols, and individual patient factors before clinical use.
