# 🏥 SmartOPD AI — Intelligent Hospital OPD Management System

### Transforming Outpatient Department Operations Through AI, Automation & Healthcare Analytics

<p align="center">
  <strong>SmartOPD AI | Aarogya Multispeciality Hospital</strong><br/>
  An Interactive Healthcare Management & Generative AI Prototype
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Healthcare%20AI-0F62FE?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Technology-HTML%20%7C%20CSS%20%7C%20JavaScript-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/AI-Google%20Gemini-8E75B2?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Data-100%25%20Synthetic-success?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Project-Academic%20Prototype-blueviolet?style=for-the-badge"/>
</p>

---

## 🌐 Project Overview

**SmartOPD AI** is an interactive hospital management prototype designed to demonstrate how Artificial Intelligence, conventional automation and operational data analytics can work together to improve Outpatient Department (OPD) management.

Developed around a fictional 150-bed multispeciality hospital in Punjab, India, the project explores how digital healthcare solutions can address common hospital operational challenges, including:

- ⏳ Long patient registration and consultation waiting times.
- 🏥 Inefficient patient queue management.
- 📅 Appointment scheduling and adherence challenges.
- 📊 Limited visibility into department-wise operational performance.
- 💬 Communication barriers between patients and hospital administration.
- 📈 Difficulty converting operational data into actionable management insights.

The platform brings together three interconnected interfaces: a multilingual Patient Assistant, a Receptionist Dashboard and a Hospital Administrator Dashboard.

**The central objective:** Demonstrate how a digitally assisted OPD ecosystem can support better patient experience, operational efficiency, data-driven management and responsible AI adoption.

> 💡 This is an academic proof-of-concept, not a production Hospital Information Management System (HIMS). All hospital information and patient records are fictional or synthetic.

---

## 🎯 Project Objectives

1. Develop a multilingual AI-powered administrative assistant for OPD-related queries.
2. Demonstrate automated patient registration and digital token generation.
3. Simulate appointment coordination and queue monitoring.
4. Analyse hospital operational performance through management KPIs.
5. Identify department-level bottlenecks using synthetic operational data.
6. Explore hypothetical improvements through What-If scenario simulation.
7. Demonstrate responsible AI guardrails and human-in-the-loop decision-making.

---

## 🖥️ Explore the Three Core Modules

### 1️⃣ Patient Assistant — AI-Powered Patient Experience

An interactive multilingual administrative chatbot designed to support patients and visitors with routine OPD-related information.

**Key capabilities:**

- 🌐 Multilingual interaction in English, Hindi and Punjabi.
- 🏥 OPD timings and department information.
- 📋 Patient registration guidance and checklists.
- 🎟️ Digital token and queue status lookup.
- ⏱️ Rule-based estimated consultation waiting time.
- ⭐ Patient feedback capture.
- 👨‍⚕️ Human escalation for clinical or administrative assistance.
- 🤖 Optional Google Gemini API integration for AI-generated responses.

**Responsible AI feature:** The assistant is designed to refuse medical diagnosis, medication recommendations and unauthorised queue prioritisation.

### 2️⃣ Receptionist Dashboard — Digital OPD Coordination

A simulated operational interface designed to support front-desk staff in managing patient movement and appointment coordination.

**Key capabilities:**

- 📝 Simulated patient registration.
- 🎟️ Sequential digital token generation.
- 📅 Scheduled appointment and walk-in tracking.
- 🏥 Department-wise queue allocation.
- 🔍 Search and filter by visit ID, token and department.
- 🔄 Patient status updates, including check-in and waiting.
- 🚦 Queue congestion alerts.
- 📊 Daily operational summaries.

**Management value:** Demonstrates how digital coordination can improve front-desk visibility and support smoother patient flow.

### 3️⃣ Hospital Administrator Dashboard — Data-Driven Decision Support

The management intelligence interface provides a consolidated view of simulated hospital operations.

**Key capabilities:**

- 📊 Seven hospital management KPIs.
- 🏥 Department-wise patient volume analysis.
- ⏱️ Consultation waiting-time analysis.
- 📈 Appointment adherence monitoring.
- 🔎 Operational bottleneck identification.
- 🧮 What-If scenario simulation.
- 🤖 AI-assisted management analysis.
- 👨‍💼 Human review and approval of recommendations.

**Management value:** Helps demonstrate how hospital administrators can use operational information to identify improvement opportunities and evaluate potential interventions.

---

## 📊 Synthetic Dataset & Operational Performance

The application generates two deterministic synthetic datasets to support its operational analysis.

| Dataset | Records | Purpose |
|---|---:|---|
| OPD Visit Dataset | 500 | Patient flow and operational analysis |
| Appointment Dataset | 225 | Appointment adherence analysis |
| Study Period | 5 working days | Simulated operational study |
| Hospital Capacity | 150 beds | Fictional hospital profile |
| OPD Departments | 5 | Department-level comparison |

### Baseline Operational KPIs

The following baseline values are embedded in the prototype and mathematically verified against its synthetic visit dataset.

| Hospital KPI | Baseline |
|---|---:|
| Registration Waiting Time | 3.15 minutes |
| Registration Processing Time | 5.01 minutes |
| Consultation Waiting Time | 12.00 minutes |
| Total OPD Turnaround Time | 37.29 minutes |
| Patient Satisfaction | 4.20 / 5 |
| Patient Throughput | 12.50 patients/hour |
| Appointment Adherence | 61.78% |

### Department Coverage

The simulation includes five OPD departments:

- General Medicine
- Orthopaedics
- Paediatrics
- Gynaecology
- Dermatology

### 📉 What-If Scenario Simulation

The administrator can compare three hypothetical operational scenarios:

| Scenario | Registration Wait Reduction | Registration Processing Reduction | Consultation Wait Reduction |
|---|---:|---:|---:|
| Scenario A – Traditional Baseline | 0% | 0% | 0% |
| Scenario B – Digitally Assisted | 15% | 15% | 5% |
| Scenario C – SmartOPD AI Enabled | 25% | 20% | 15% |

Interactive sliders also allow users to modify assumptions and explore projected operational outcomes.

**Important:** These are mathematical projections, not measured improvements or proven real-world AI outcomes.

---

## ⚙️ Technology Stack

| Technology | Application |
|---|---|
| HTML5 | Application structure |
| CSS3 | Responsive interface and dashboard styling |
| JavaScript | Application logic and interactive functions |
| Google Gemini API | Optional generative AI integration |
| Synthetic Data Generation | Simulated OPD visits and appointments |
| CSV Export | Dataset extraction for Excel / Google Sheets |
| Rule-Based Analytics | Queue calculations and KPI analysis |

### 🧠 Technology Architecture

SmartOPD AI combines five distinct layers:

1. **Conventional Automation:** Registration, token generation and patient status updates.
2. **Operational Analytics:** Waiting-time calculations, KPI measurement and department comparisons.
3. **Generative AI:** Multilingual administrative assistance and management summaries.
4. **Responsible AI Guardrails:** Restrictions on clinical advice and personal information.
5. **Human Oversight:** Authorised hospital staff retain responsibility for operational and clinical decisions.

---

## 🛡️ Responsible AI & Patient Data Protection

Healthcare AI must prioritise patient safety, privacy and accountability.

SmartOPD AI incorporates the following prototype-level safeguards:

- 🚫 No real patient records or identifiable patient information.
- 🔒 Basic pattern-based detection of phone numbers and Aadhaar-like identifiers.
- 🩺 Refusal of medical diagnosis and medication-related requests.
- ⚖️ Restrictions against unauthorised queue-priority changes.
- 👨‍⚕️ Human escalation for clinical assistance.
- 📋 Use of a fictional approved hospital knowledge base.
- 📊 Clear distinction between baseline data and hypothetical projections.

**Human-in-the-loop principle:** AI can support administrative analysis, but it does not replace qualified healthcare professionals or authorised hospital management decisions.

*Note: These are demonstration safeguards, not a comprehensive privacy or security system. They do not establish DPDP Act compliance or make the prototype suitable for processing real patient information.*

---

## 🚀 Getting Started

You can run this prototype locally without installing a development framework.

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/smartopd-ai-hospital-management.git
```

### Step 2: Open the project folder

```bash
cd smartopd-ai-hospital-management
```

### Step 3: Launch the application

Save the HTML application as `index.html`.

Open the file directly in Google Chrome, Safari or another modern web browser.

### Step 4: Explore the modules

Navigate through:

- Home Overview
- Patient Assistant
- Receptionist Dashboard
- Hospital Admin & Scenario Simulation

### Step 5: Optional Gemini API Integration

To experiment with live AI-generated responses:

1. Obtain an API key through Google AI Studio.
2. Open the SmartOPD AI application.
3. Enter the API key in the optional connection field.
4. Select an available model.
5. Click Connect.
6. Test administrative queries in the Patient Assistant.

**Security warning:** This prototype sends requests directly from the browser. Do not use a personal or production API key in a publicly deployed version. A secure backend with server-side secret management is required before deployment.

---

## 📥 Dataset & Prompt Export

The application includes an export interface accessible through **Download CSVs & Prompts**.

Users can download:

- `SmartOPD_Synthetic_Visits.csv` — 500 synthetic OPD visit records.
- `SmartOPD_Appointment_Schedule.csv` — 225 synthetic appointment records.

The interface also displays the system prompt and fictional hospital knowledge base used by the AI assistant.

These datasets can be explored further using:

- Microsoft Excel
- Google Sheets
- Python / Pandas
- Power BI

This creates an opportunity to extend the project into advanced hospital operations analytics.

---

## 💼 Healthcare Management Applications

SmartOPD AI demonstrates potential use cases relevant to:

| Hospital Function | Potential Application |
|---|---|
| Hospital Operations | OPD workflow and patient-flow monitoring |
| Front Office | Registration and token management |
| Patient Experience | Multilingual administrative assistance |
| Quality Management | Waiting-time and service performance monitoring |
| Hospital Administration | KPI reporting and bottleneck analysis |
| Digital Health | Generative AI and automation exploration |
| Strategy & Planning | Scenario modelling and operational improvement |

---

## 🔮 Future Scope

The current prototype provides a foundation for further development.

Potential enhancements include:

- 🔐 Secure authentication and role-based access.
- 🗄️ Backend database and structured data management.
- 📱 Mobile-friendly patient interface.
- 📅 Real appointment booking integration.
- 🔔 Automated appointment reminders.
- 📊 Advanced visual analytics using Power BI.
- 🧠 More comprehensive multilingual AI evaluation.
- 🔒 Privacy-preserving data processing and stronger security controls.
- 📈 Real-time integration with hospital information systems.
- 🏥 Integration with ABDM-compatible workflows, subject to applicable standards and approvals.

---

## 🎓 Academic Context

**Programme:** MBA Healthcare & Hospital Management  
**Institution:** Chitkara Business School, Chitkara University, Punjab  
**Project Domain:** Artificial Intelligence & Machine Learning in Healthcare  
**Project Category:** Hospital Operations Management | Digital Health | Generative AI

### Key Learning Outcomes

Through this project, the following healthcare-management and technology concepts are demonstrated:

- Understanding the role of AI in hospital operations.
- Applying automation to administrative workflows.
- Using operational data for management decision-making.
- Identifying patient-flow bottlenecks.
- Understanding KPI-based hospital performance measurement.
- Exploring prompt-based generative AI applications.
- Recognising AI limitations, privacy concerns and the importance of human oversight.

---

## 👩‍💻 Skills Demonstrated

`Healthcare Operations` `Hospital Administration` `OPD Management` `Digital Health` `Generative AI` `Google Gemini API` `Prompt Engineering` `HTML5` `CSS3` `JavaScript` `Data Analytics` `KPI Monitoring` `Process Improvement` `Responsible AI` `Decision Support`

---

## ⚠️ Disclaimer

SmartOPD AI is an educational and academic demonstration developed using fictional hospital information and synthetic datasets.

It is not a certified Hospital Information System, Electronic Health Record platform or clinical decision-support tool.

It must not be used for real patient registration, clinical diagnosis, prescriptions, emergency triage or actual hospital operational decisions.

All projected improvements are illustrative and require real-world validation before implementation.

---

## ⭐ Project Vision

**Moving from reactive OPD management to intelligent, data-informed and patient-centred healthcare operations.**

The future of hospital management is not simply about adopting AI. It is about understanding where automation creates value, where analytics supports better decisions, and where human judgement must remain central.

If you find this project interesting, feel free to explore the prototype, review the synthetic datasets and share your feedback.

⭐ Star this repository if you find it useful!

---

<p align="center">
  <strong>SmartOPD AI — Smarter Operations. Better Patient Experience. Responsible Innovation.</strong>
</p>

