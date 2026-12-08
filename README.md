# 🛡️ FundTrail – AI-Driven Financial Cybercrime Investigation & Suspicious Fund-Flow Detection System

<p align="center">

**An AI-powered cybersecurity investigation platform for detecting suspicious financial transactions, tracing fraudulent fund movements, and supporting digital financial crime investigations.**

</p>

---

## 📌 Project Overview

**FundTrail** is an AI-driven cybersecurity and financial crime investigation system designed to identify suspicious financial activities, detect fraudulent transaction patterns, and trace potentially malicious fund movements across interconnected bank accounts.

Financial cybercrimes such as online banking fraud, phishing-related financial fraud, money laundering, and unauthorized fund transfers often involve multiple accounts and complex transaction networks.

FundTrail addresses these challenges by combining **Machine Learning, Graph-Based Transaction Analysis, Anomaly Detection, Explainable AI, and Digital Evidence Integrity** into a unified investigation platform.

The system analyzes transaction records, identifies suspicious account relationships, detects abnormal fund-flow patterns, calculates risk scores, and generates investigation reports to assist cybersecurity analysts and financial crime investigators.

---

## 🎯 Project Objectives

- Detect potentially fraudulent financial transactions using machine learning.
- Identify suspicious account relationships and fund-transfer networks.
- Detect money-movement patterns such as layering, fan-in, fan-out, and transaction cycles.
- Identify abnormal transaction frequency, velocity, and monetary values.
- Generate explainable risk assessments for suspicious activities.
- Maintain investigation records and digital evidence integrity.
- Support investigators through visual transaction analysis and structured reporting.

---

## 🚨 Key Cybersecurity Features

### 1. AI-Based Fraud Detection
- Random Forest-based transaction classification.
- Identification of suspicious and potentially fraudulent transactions.
- Behaviour-based analysis of financial activities.
- Anomaly detection to identify unusual transaction behaviour.
- Machine learning-based risk identification.

### 2. Graph-Based Fund Flow Investigation
- Visual representation of interconnected bank accounts.
- Directed transaction network analysis.
- Identification of suspicious fund-transfer paths.
- Detection of circular transactions and transaction cycles.
- Fan-in and fan-out pattern identification.
- Detection of layering and rapid fund movement.
- Identification of highly connected accounts.

### 3. Suspicious Activity Detection
The system evaluates multiple transaction characteristics:

| Detection Pattern | Purpose |
|---|---|
| Transaction Cycles | Identifies circular fund movements |
| Fan-In | Detects multiple accounts transferring funds into one account |
| Fan-Out | Detects one account distributing funds across multiple accounts |
| Layering | Identifies complex multi-account fund movements |
| Rapid Transactions | Detects unusually frequent fund transfers |
| High Transaction Value | Identifies unusually large transactions |
| Account Connectivity | Identifies accounts with suspicious network relationships |
| Transaction Velocity | Evaluates the speed and frequency of fund movements |

### 4. Risk Scoring and Explainable AI
- Combines machine learning predictions and transaction-network analysis.
- Calculates a weighted risk score.
- Categorizes suspicious activities based on risk severity.
- Provides explanations for generated alerts.
- Helps investigators understand why a transaction or account has been flagged.

**Risk Score Components:**

- Machine Learning Score – 35%
- Graph Analysis Score – 30%
- Transaction Analysis Score – 15%
- Transaction Velocity Score – 20%

### 5. Digital Evidence Integrity
- SHA-256 cryptographic hashing for evidence integrity verification.
- Maintains evidence-related investigation records.
- Supports case-wise evidence management.
- Generates structured investigation reports.
- Helps identify unauthorized modifications to archived evidence through hash verification.

### 6. Investigation and Case Management
- Import financial transaction records through CSV and Excel files.
- Validate and normalize transaction data.
- Identify duplicate records and invalid transaction information.
- Manage investigation cases.
- Maintain transaction timelines.
- Identify repeated accounts across investigation cases.
- Export investigation reports in PDF and CSV formats.

---

## 🔐 Security Implementation

FundTrail incorporates security mechanisms to protect investigation data and restrict unauthorized access.

| Security Mechanism | Implementation |
|---|---|
| Password Security | bcrypt password hashing |
| Authentication | JWT-based authentication |
| Access Control | Role-Based Access Control (RBAC) |
| Request Protection | CSRF protection |
| API Security | Rate limiting |
| Evidence Integrity | SHA-256 hashing |
| Accountability | Audit logging |
| Data Protection | Database-backed investigation records |
| Authentication Security | Two-Factor Authentication (2FA) |

---

## 🧠 Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Frontend | HTML, CSS, JavaScript |
| Graph Visualization | D3.js |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Database | SQLite / MySQL |
| File Processing | OpenPyXL |
| Security | bcrypt, JWT, CSRF Protection |
| Deployment | Docker |

---

## ⚙️ System Workflow

1. **Data Collection:** Import transaction records from CSV or Excel files.
2. **Data Validation:** Validate, normalize, and preprocess transaction information.
3. **Transaction Analysis:** Examine transaction values, frequencies, and account relationships.
4. **Machine Learning Analysis:** Apply trained machine learning models to identify suspicious behaviour.
5. **Graph Analysis:** Construct transaction networks and identify suspicious fund-flow patterns.
6. **Risk Assessment:** Combine detection results to calculate suspicious activity risk scores.
7. **Investigation:** Visualize account relationships, review alerts, and investigate transaction histories.
8. **Evidence Management:** Maintain evidence records and verify integrity using SHA-256.
9. **Report Generation:** Generate structured PDF and CSV investigation reports.

---

## 📊 Machine Learning Model Evaluation

The Random Forest model was evaluated using a held-out test dataset.

**Dataset and Evaluation Details:**

- Total transactions: 489
- Total accounts: 616
- Training and validation split: 75% / 25%
- Training samples: 462
- Held-out test samples: 154
- Cross-validation: 5-fold

### Random Forest Performance

| Evaluation Metric | Result |
|---|---:|
| Precision | 91.1% |
| Recall | 94.4% |
| F1-Score | 92.7% |
| ROC-AUC (Cross-validation) | 0.9879 |

### Combined Risk Detection Performance

| Evaluation Metric | Result |
|---|---:|
| Precision | 98.0% |
| Recall | 90.7% |
| F1-Score | 94.2% |
| False Positives | 1 |
| False Negatives | 5 |

*Note: These are results from the project's current experimental dataset and evaluation setup. They should not be interpreted as guaranteed real-world financial fraud detection accuracy.*

---

## 🏗️ System Architecture

```text
             Transaction Data
              (CSV / Excel)
                    |
                    v
          Data Validation & Processing
                    |
                    v
             Feature Extraction
                    |
          +---------+---------+
          |                   |
          v                   v
    Machine Learning     Graph Analysis
    (Random Forest)      (Fund Flow Network)
          |                   |
          v                   v
    Fraud Prediction     Pattern Detection
          |                   |
          +---------+---------+
                    |
                    v
             Risk Assessment
                    |
                    v
          Explainable AI Alerts
                    |
                    v
          Investigation Dashboard
                    |
          +---------+---------+
          |                   |
          v                   v
     Case Management     Evidence Integrity
          |                   |
          +---------+---------+
                    |
                    v
            Investigation Reports
```

---

## 🚀 Installation and Execution

### Prerequisites
- Python 3.11+
- Git
- pip

### Setup

```bash
git clone https://github.com/HackDreamer/Fundtrail_Analysis.git
cd Fundtrail_Analysis
pip install -r requirements.txt
```

### Run the Application

```bash
fundtrail.bat
```

The application will start using the configured local environment and database settings.

---
## 🎯 Applications

- Financial cybercrime investigation.
- Online banking fraud detection.
- Suspicious transaction monitoring.
- Money laundering pattern analysis.
- Digital financial forensics.
- Fraudulent account relationship analysis.
- Cybersecurity investigation and threat intelligence support.

---

## 🔮 Future Enhancements

- Integration with real-time transaction monitoring systems.
- Advanced deep learning-based anomaly detection.
- Enhanced graph-based financial crime investigation.
- Integration with external threat intelligence sources.
- Improved investigation automation.
- Advanced forensic evidence management.
- Scalable processing for large financial transaction datasets.

---

## ⚠️ Disclaimer

FundTrail is an academic cybersecurity project developed for educational, research, and investigative-support purposes.

The system identifies potentially suspicious financial activities based on available transaction data and analytical models. Its alerts and risk scores are not definitive proof of financial crime and should be reviewed by qualified investigators before any operational or legal decisions are made.

---

## 👩‍💻 Developer

**Haripriya E**

- GitHub: [@HackDreamer](https://github.com/HackDreamer)
- LinkedIn: [Haripriya E](https://www.linkedin.com/in/haripriya-e-26b6252a4/)

**Project:** FundTrail – AI-Driven Financial Cybercrime Investigation and Suspicious Fund-Flow Detection System

**Domain:** Cybersecurity | Digital Forensics | Financial Crime Investigation | Machine Learning

---
## 📄 License

This project is developed for academic, educational, and research purposes.

All rights reserved. Unauthorized copying, modification, distribution, or commercial use of this project without prior permission from the author is prohibited.

---
<p align="center">

**Built to support smarter financial cybercrime investigations through AI, cybersecurity, and digital forensics.**

</p>
