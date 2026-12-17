---
layout: default
title: 电子随机信封 — 临床试验随机化分配工具
---
# 📋 电子随机信封 — 临床试验随机化分配与管理平台

> 🌐 **语言 / Language：** [中文](#-电子随机信封--临床试验随机化分配与管理平台) ｜ [English](#-electronic-randomization-envelope--clinical-trial-randomization-allocation--management-platform)

> 一款基于微信小程序的**临床试验随机化分配与管理系统**，完整继承传统纸质随机信封“先确认入组、再获取分组”的分配隐匿机制，支持管理员、统计师、研究者三种角色协同工作，实现从项目创建到受试者入组的全流程数字化管理，适用于研究者发起的随机对照试验（RCT）。

---
## 📌 工具定位
在随机对照试验（RCT）中，随机化分组是控制选择偏倚、保证组间可比性的核心环节。传统纸质随机信封虽能有效保障分配隐匿，但在多中心研究、大规模入组及实时数据管理场景下，面临分发繁琐、配额同步困难、数据追溯不便等局限。

**电子随机信封** 将物理信封的“填写—核对—拆封—获取结果”流程完整映射至数字化操作，在保留传统信封核心机制、实现分配隐匿的基础上，通过**三种角色协同**的设计，实现了从项目配置到受试者入组的全流程闭环管理。

---
## 👥 角色与权限
### 管理员 (Admin)
- 创建临床研究项目（设置项目名称、ID、分组方案、分层方案）
- 创建并管理用户账号（研究者、统计师）
- 为用户分配项目权限
- 管理全部项目的配置与用户

### 统计师 (Statistician)
- 查看自己被授权的项目列表及入组进度
- **下载空白随机方案模板**（CSV格式）
- **上传已填写的随机化方案表**（分层、序列号、分组结果）
- 项目开始入组后，若已有入组记录则无法覆盖方案，确保数据安全

### 研究者 (Researcher)
- 选择自己被授权的项目
- **录入受试者信息**（受试者编号、姓名缩写、分层选择）
- **实时查看剩余名额**（分层配额动态显示）
- **确认入组条件**（六项伦理确认，强制逐项勾选）
- **获取随机分组结果**（系统按分层、序列号自动分配）
- 查看历史入组记录（支持按编号/缩写搜索、按分组/分层/研究者筛选、按时间/编号排序、导出CSV）

---
## 🎯 核心业务流程
系统严格遵循传统纸质随机信封的五个标准操作步骤，通过流程控制强制保障分配隐匿：

### 步骤一：管理员创建项目与用户
1. 管理员登录系统，创建新项目（设置项目名称、ID、分组列表、分层列表）
2. 管理员创建统计师账号，并为其分配项目
3. 管理员创建研究者账号，并为其分配项目

### 步骤二：统计师配置随机方案
1. 统计师登录系统，进入被授权的项目
2. 下载空白随机方案模板（CSV格式，列头：分层、序列号、分组结果）
3. 按照分层和序列号填写分组结果，保存为CSV文件
4. 上传随机方案表，系统自动解析并存储

> ⚠️ **重要**：若项目已有入组记录，则无法覆盖随机方案，确保已入组受试者的分组结果不被篡改。

### 步骤三：研究者执行入组随机化
1. 研究者登录系统，选择被授权的项目
2. **确认入组资格**：逐项确认受试者符合入选标准、不符合排除标准、已签署知情同意书
3. **填写受试者信息**：录入受试者编号、姓名缩写，选择分层
4. **实时配额查询**：系统自动显示该分层当前剩余可入组例数
5. **最终确认**：六项伦理条款全部勾选后方可提交
6. **获取分组结果**：点击“确认入组”即执行随机分配，系统按分层+序列号顺序自动分配分组，结果即时显示
7. **历史记录**：所有入组记录自动存储，支持按编号/缩写搜索、按分组/分层/研究者筛选、按时间/编号排序、导出CSV

---
## 🔍 可溯源的入组记录
每一例入组结果都会与执行登记的研究者账号绑定，确保入组过程全程可追溯、可核查：

- **记录研究者身份**：系统写入每条入组记录时，自动记录确认入组的研究者登录账号（`confirmedBy`）以及确认时间（`confirmTime`）。
- **记录分配要素**：同时完整保存受试者编号、姓名缩写、分层、序列号、分组结果、分配时间与所属项目编号。
- **历史页可追溯**：历史记录表格中直接显示“研究者”一列，并支持按研究者筛选，可快速查看某位研究者登记的全部入组病例。
- **导出文件可核查**：导出的 CSV 文件包含受试者编号、姓名缩写、分层信息、序列号、分组结果、分配时间、确认人员、确认时间、项目编号与项目名称，可直接用于核查与归档。

---
## 🔒 核心机制（“先确认、后拆封”）
步骤一至步骤三（确认入组资格、填写受试者信息、核对信息）必须在步骤四（获取分组结果）之前全部完成，这一操作顺序在软件中通过流程控制强制保障，与纸质信封“先写后拆”的逻辑完全一致，从根本上维护了分配隐匿的完整性。

---
## 🛠️ 技术实现
- **运行平台**：微信小程序，无需下载安装，即开即用
- **前端**：微信小程序原生框架（WXML + WXSS + JavaScript）
- **后端**：腾讯云开发 + Node.js 云函数
- **数据存储**：腾讯云数据库，数据全程加密传输
- **核心功能**：分层随机分配、实时配额控制、编号唯一性校验、伦理确认清单、完整审计追溯
- **安全机制**：项目级数据隔离、身份验证、操作审计日志

---
## 📱 如何使用
本工具已正式上线，研究者可联系本人免费开通使用。

> 微信搜索 **“随机化信封”** 即可找到小程序。
> 如需开通项目账号，请联系研究者获取管理员分配权限。

> 🌐 **语言说明**：本介绍页提供中文与英文两个版本，用户可根据需要选择中文或英文阅读（页面顶部可一键切换）。

---
## 📷 小程序二维码
> <img width="258" height="258" alt="二维码" src="https://github.com/user-attachments/assets/49259eaf-df56-4f59-a168-f8d675d52928" />

---
## 🖼️ 使用界面示例
<img width="356" height="680" alt="image" src="https://github.com/user-attachments/assets/f75e9698-2791-427c-8bbf-3472fe74c428" />
<img width="356" height="680" alt="image" src="https://github.com/user-attachments/assets/d747a5ca-782d-4c59-b964-7464c7db8213" />
<img width="356" height="680" alt="image" src="https://github.com/user-attachments/assets/79c109ee-e7ec-4df8-8e33-323c458d51d1" />
<img width="356" height="680" alt="image" src="https://github.com/user-attachments/assets/1a3f6a1c-d19e-4f23-bf0b-126a9d1ee18b" />

---
## 📬 联系与反馈
- **研究者**：马燕军（myj@xwhosp.org）
欢迎同行交流与合作！

---
## 📝 引用格式 / Citation

**中文引用格式（GB/T 7714）**&#8203;

> 马燕军. 电子随机信封——临床试验随机化分配与管理平台[EB/OL]. (2026). https://markmayanjun.github.io/envelope/.

**English Citation (APA 7th)**&#8203;

> Ma, Y. (2026). *Electronic randomization envelope: Clinical trial randomization, allocation, and management platform* [WeChat Mini Program]. https://markmayanjun.github.io/envelope/.

---
<small>
<b>建议引用格式</b><br>
马燕军. 电子随机信封——临床试验随机化分配与管理平台[EB/OL]. (2026). https://markmayanjun.github.io/envelope/.
</small>

---
---

# 📋 Electronic Randomization Envelope — Clinical Trial Randomization, Allocation & Management Platform

> 🌐 **Language / 语言：** [English](#-electronic-randomization-envelope--clinical-trial-randomization-allocation--management-platform) ｜ [中文](#-电子随机信封--临床试验随机化分配与管理平台)

> A **clinical trial randomization, allocation, and management system** built as a WeChat Mini Program. It fully inherits the allocation concealment mechanism of traditional paper randomization envelopes —  **“confirm enrollment first, then reveal allocation”** &#8203; — and supports three roles (Administrator, Statistician, and Researcher) working together. It delivers end-to-end digital management from project setup to subject enrollment, and is designed for investigator-initiated randomized controlled trials (RCTs).

---
## 📌 Positioning
In randomized controlled trials (RCTs), randomization is essential for controlling selection bias and ensuring comparability between groups. Although traditional paper randomization envelopes effectively preserve allocation concealment, they face limitations in multicenter studies, large-scale enrollment, and real-time data management — such as cumbersome distribution, difficulty synchronizing quotas, and inconvenient data traceability.

The **Electronic Randomization Envelope** maps the physical envelope workflow — "fill in, verify, open, obtain result" — onto digital operations. While retaining the core mechanism and allocation concealment of traditional envelopes, its **three-role collaboration** design creates a complete closed loop from project configuration to subject enrollment.

---
## 👥 Roles & Permissions
### Administrator (Admin)
- Create clinical research projects (project name, ID, group list, stratification list)
- Create and manage user accounts (researchers, statisticians)
- Assign project permissions to users
- Manage the configuration and users of all projects

### Statistician
- View the list of projects authorized to them and enrollment progress
- **Download a blank randomization scheme template** (CSV format)
- **Upload the completed randomization scheme table** (stratification, sequence number, group allocation)
- Once enrollment has started, the scheme cannot be overwritten if enrollment records exist, protecting data integrity

### Researcher
- Select a project authorized to them
- **Enter subject information** (subject ID, initials, stratification)
- **View real-time remaining quota** (displayed dynamically by stratification)
- **Confirm enrollment criteria** (six ethics confirmations, each must be checked)
- **Obtain the randomization result** (the system automatically allocates by stratification and sequence number)
- View enrollment history (search by subject ID/initials, filter by group/stratification/researcher, sort by time/subject ID, export CSV)

---
## 🎯 Core Workflow
The system strictly follows the five standard steps of traditional paper randomization envelopes, enforcing allocation concealment through workflow control:

### Step 1: The administrator creates projects and users
1. The administrator signs in and creates a new project (project name, ID, group list, stratification list)
2. The administrator creates statistician accounts and assigns projects to them
3. The administrator creates researcher accounts and assigns projects to them

### Step 2: The statistician configures the randomization scheme
1. The statistician signs in and enters an authorized project
2. Downloads the blank randomization scheme template (CSV, columns: Stratification, Sequence Number, Group Result)
3. Fills in group results by stratification and sequence number, and saves as a CSV file
4. Uploads the scheme table; the system parses and stores it automatically

> ⚠️ **Important**: If a project already has enrollment records, the randomization scheme cannot be overwritten, ensuring that the allocation results of enrolled subjects cannot be tampered with.

### Step 3: The researcher performs enrollment randomization
1. The researcher signs in and selects an authorized project
2. **Confirm eligibility**: confirm item by item that the subject meets the inclusion criteria, does not meet any exclusion criteria, and has signed the informed consent form
3. **Enter subject information**: subject ID, initials, and stratification
4. **Real-time quota check**: the system automatically displays the remaining enrollable quota for that stratification
5. **Final confirmation**: submission is allowed only after all six ethics clauses are checked
6. **Obtain the group allocation**: click "Confirm Enrollment" to execute randomization; the system allocates the group automatically by stratification + sequence number, and the result is displayed immediately
7. **History records**: all enrollment records are stored automatically, with search by subject ID/initials, filter by group/stratification/researcher, sort by time/subject ID, and CSV export

---
## 🔍 Traceable Enrollment Records
Every enrollment result is bound to the researcher account that registered it, so the entire enrollment process is traceable and verifiable:

- **Researcher identity recorded**: when writing each enrollment record, the system automatically records the confirming researcher's login account (`confirmedBy`) and confirmation time (`confirmTime`).
- **Allocation details recorded**: subject ID, initials, stratification, sequence number, group result, allocation time, and project ID are all stored in full.
- **Traceable in the history page**: the history table displays a "Researcher" column and supports filtering by researcher, so all cases registered by a given researcher can be reviewed quickly.
- **Verifiable in exports**: the exported CSV includes subject ID, initials, stratification, sequence number, group result, allocation time, confirming researcher, confirmation time, project ID, and project name — ready for verification and archiving.

---
## 🔒 Core Mechanism ("Confirm First, Open Later")
Steps 1–3 (confirming eligibility, entering subject information, verifying information) must be completed before Step 4 (obtaining the group result). This order is enforced by workflow control in the software, which is fully consistent with the "write first, open later" logic of paper envelopes, fundamentally preserving the integrity of allocation concealment.

---
## 🛠️ Technical Implementation
- **Platform**: WeChat Mini Program — no download or installation required
- **Front end**: Native WeChat Mini Program framework (WXML + WXSS + JavaScript)
- **Back end**: Tencent CloudBase + Node.js cloud functions
- **Data storage**: Tencent Cloud Database, with encrypted transmission throughout
- **Core functions**: stratified randomization, real-time quota control, subject ID uniqueness validation, ethics confirmation checklist, complete audit trail
- **Security**: project-level data isolation, identity authentication, operation audit logs

---
## 📱 How to Use
The tool is officially live. Researchers may contact the author to activate an account free of charge.

> Search **"随机化信封" (Randomization Envelope)**&#8203; in WeChat to find the Mini Program.
> To activate a project account, please contact the researcher for administrator-assigned access.

> 🌐 **Language note**: This introduction page is available in both Chinese and English. Users can choose either language using the links at the top of the page.

---
## 📷 Mini Program QR Code
> <img width="258" height="258" alt="QR code" src="https://github.com/user-attachments/assets/49259eaf-df56-4f59-a168-f8d675d52928" />

---
## 🖼️ Interface Screenshots
<img width="356" height="680" alt="image" src="https://github.com/user-attachments/assets/f75e9698-2791-427c-8bbf-3472fe74c428" />
<img width="356" height="680" alt="image" src="https://github.com/user-attachments/assets/d747a5ca-782d-4c59-b964-7464c7db8213" />
<img width="356" height="680" alt="image" src="https://github.com/user-attachments/assets/79c109ee-e7ec-4df8-8e33-323c458d51d1" />
<img width="356" height="680" alt="image" src="https://github.com/user-attachments/assets/1a3f6a1c-d19e-4f23-bf0b-126a9d1ee18b" />

---
## 📬 Contact & Feedback
- **Researcher**: Yajun Ma (myj@xwhosp.org)
Feedback and collaboration from colleagues are welcome!

---
## 📝 Citation

**English Citation (APA 7th)**&#8203;

> Ma, Y. (2026). *Electronic randomization envelope: Clinical trial randomization, allocation, and management platform* [WeChat Mini Program]. https://markmayanjun.github.io/envelope/.

**中文引用格式（GB/T 7714）**&#8203;

> 马燕军. 电子随机信封——临床试验随机化分配与管理平台[EB/OL]. (2026). https://markmayanjun.github.io/envelope/.

---
<small>
<b>Suggested Citation</b><br>
Ma, Y. (2026). <i>Electronic randomization envelope: Clinical trial randomization, allocation, and management platform</i> [WeChat Mini Program]. https://markmayanjun.github.io/envelope/.
</small>
