# 🧬 Hybrid Quantum-AI Drug Candidate Discovery Platform

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-AI-orange)
![Quantum Computing](https://img.shields.io/badge/Quantum%20Computing-Qiskit-purple)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

> An intelligent, research-oriented drug discovery platform integrating Artificial Intelligence, Quantum Computing, and Molecular Docking for efficient drug candidate prediction, optimization, and prioritization.

---

## 🎓 Project Information

| Particular | Details |
|---|---|
| University | MIT Art, Design & Technology University, Pune |
| Department | School of Computing |
| Program | B.Tech Computer Science and Engineering |
| Specialization | Artificial Intelligence and Analytics |
| Academic Year | 2026–2027 |
| Group ID | BCAIAA73 |
| Team Name | QuadraTech |
| Project Type | Final-Year Engineering Project |
| Domain | Healthcare & Medical |
| Faculty Mentor | Prof. Monali Tingane |
| Industry Mentor | Rupesh Bhagat |
| Project Status | Completed & Approved |
| Project Progress | 100% |
| SDG Mapping | SDG 3 – Good Health and Well-being |

---

## 🔬 Project Overview

The **Hybrid Quantum-AI Drug Candidate Discovery Platform** is a full-stack computational drug discovery application that combines machine learning, quantum optimization, and molecular docking to identify and prioritize potential drug candidates.

The platform analyzes molecular datasets, extracts chemical features, predicts biological activity, optimizes candidate selection using quantum algorithms, and evaluates molecular binding affinity.

It provides an interactive research dashboard that integrates multiple stages of computational drug discovery into a unified workflow.

---

## 🎯 Project Objectives

- Automate drug candidate identification and screening.
- Predict molecular bioactivity using machine learning algorithms.
- Optimize molecular candidate selection using quantum computing.
- Evaluate protein-ligand interactions through molecular docking.
- Compare classical and quantum optimization techniques.
- Generate candidate rankings and scientific reports.
- Provide an interactive and user-friendly research platform.

---

## ✨ Key Features

- AI-powered drug candidate prediction.
- Automated molecular data preprocessing.
- Molecular feature extraction using RDKit.
- Random Forest and XGBoost ensemble models.
- Quantum optimization using QAOA and Qiskit.
- Classical and quantum optimization comparison.
- Molecular docking using AutoDock Vina.
- Interactive 3D molecular visualization.
- Drug-likeness evaluation using Lipinski's Rule of Five.
- Automated candidate ranking and report generation.
- JWT-based secure authentication.
- Responsive research dashboard.

---

## 👩‍💻 My Role

**Name:** Divya Shahaji Thakur

**Role:** Project Team Member – AI & Software Development

**Team:** QuadraTech

As a member of QuadraTech, I participated in the collaborative development of a hybrid quantum-AI drug discovery platform as part of our final-year engineering project.

### Project Work Areas

- Research and molecular dataset analysis.
- AI-based drug candidate prediction.
- Molecular data preprocessing and feature extraction.
- Quantum optimization and scientific workflow integration.
- Web application development and system integration.
- System testing and validation.
- Technical documentation and research activities.

These work areas represent the collaborative project scope.

**GitHub:** [DivyaThakur17](https://github.com/DivyaThakur17)

---

## ⚙️ System Architecture

```text
Molecular Dataset (ChEMBL)
            |
            v
     Data Preprocessing
            |
            v
 Molecular Feature Extraction
            |
            v
    AI-Based Prediction
 (Random Forest & XGBoost)
            |
            v
     Candidate Filtering
            |
            v
    Quantum Optimization
      (QAOA & QUBO)
            |
            v
     Molecular Docking
      (AutoDock Vina)
            |
            v
    Scientific Validation
            |
            v
 Final Candidate Ranking
            |
            v
 Interactive Web Dashboard
```

---

## 🧪 Nine-Stage Scientific Pipeline

| Stage | Module | Description |
|---|---|---|
| 1 | Data Collection | Collect molecular bioactivity data from ChEMBL |
| 2 | Data Preprocessing | Clean datasets and standardize IC50 and pIC50 values |
| 3 | Feature Extraction | Generate molecular descriptors and Morgan fingerprints |
| 4 | AI Prediction | Predict molecular bioactivity using ML models |
| 5 | Candidate Filtering | Evaluate drug-likeness using Lipinski's Rule of Five |
| 6 | Quantum Optimization | Optimize candidate selection using QAOA and QUBO |
| 7 | Molecular Docking | Calculate molecular binding affinity |
| 8 | Validation | Perform scientific checks and confidence scoring |
| 9 | Final Ranking | Generate composite scores and candidate rankings |

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, TypeScript, HTML, CSS, Tailwind CSS, Vite |
| Backend | Python, FastAPI, SQLAlchemy, Pydantic, Uvicorn |
| Database | PostgreSQL, SQLite |
| Machine Learning | Scikit-learn, Random Forest, XGBoost |
| Data Science | Pandas, NumPy |
| Molecular Analysis | RDKit, Morgan Fingerprints |
| Quantum Computing | Qiskit, QAOA, QUBO |
| Molecular Docking | AutoDock Vina, Meeko |
| Visualization | Recharts, 3Dmol.js |
| Authentication | JWT, Passlib, Bcrypt |
| Background Processing | Redis, Celery |
| Infrastructure | Docker, Docker Compose |
| Development Tools | VS Code, Jupyter Notebook, Google Colab, Postman |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
Hybrid-Quantum-AI-Drug-Discovery/
|
|-- backend/
|-- frontend/
|-- data/
|   |-- raw/
|-- docking/
|-- ml/
|-- models/
|-- quantum/
|-- scripts/
|-- .gitignore
|-- README.md
|-- docker-compose.yml
```

---

## 🚀 Installation and Setup

### Prerequisites

- Python 3.10+
- Node.js 18+
- npm
- Git
- Docker (Optional)

### 1. Clone the Repository

```bash
git clone https://github.com/DivyaThakur17/Hybrid-Quantum-AI-Drug-Discovery.git

cd Hybrid-Quantum-AI-Drug-Discovery
```

### 2. Backend Setup

```bash
cd backend
pip install -r requirements.txt
```

Configure the environment variables in the `.env` file:

```env
DATABASE_URL=sqlite:///./hybrid_drug_discovery.db
SECRET_KEY=replace-with-a-secure-random-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
```

Start the backend:

```bash
python run.py
```

Alternatively:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

- Backend API: http://localhost:8000
- Swagger Documentation: http://localhost:8000/docs
- Health Endpoint: http://localhost:8000/api/health

### 3. Frontend Setup

Open a separate terminal from the project root.

```bash
cd frontend
npm install
npm run dev
```

Frontend Application: http://localhost:5173

### 4. Docker Setup (Optional)

```bash
docker-compose up --build
```

---

## 📊 Database Architecture

| Database Table | Purpose |
|---|---|
| users | User authentication and account management |
| targets | Biological protein targets |
| experiments | Scientific experiment tracking |
| molecules | Molecular structures and SMILES data |
| model_versions | Machine learning model performance |
| predictions | Molecular bioactivity predictions |
| quantum_optimizations | Quantum optimization configurations |
| quantum_candidates | Selected molecular candidates |
| docking_runs | Molecular docking experiments |
| docking_results | Binding affinity results |
| final_rankings | Final candidate scores and rankings |

---

## 📈 Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- R² Score
- Predicted pIC50
- Molecular Binding Affinity (kcal/mol)
- Drug-likeness Score
- Quantum and Classical Optimization Comparison
- Composite Candidate Ranking Score

---

## 📅 Development Milestones

| Sprint | Deliverable | Duration | Status |
|---|---|---|---|
| Sprint 1 | Research and Data Collection | 20 Jul – 7 Aug 2026 | Completed |
| Sprint 2 | System Design and Workflow | 12 Aug – 11 Sep 2026 | Completed |
| Sprint 3 | Molecular Docking Integration | 15 Sep – 15 Oct 2026 | Completed |
| Sprint 4 | User Interface Integration | 12 Oct – 2 Nov 2026 | Completed |

The project was developed through an agile development framework with 12 verified mentor interaction meetings.

---

## 📝 Research Publication

**Research Area:** Hybrid Quantum-AI Drug Discovery

**Publication Status:** Communicated

**Conference Year:** 2027

The research focuses on integrating artificial intelligence, quantum optimization, and molecular docking into an end-to-end computational drug discovery platform.

---

## 🌍 Applications

- Pharmaceutical research.
- Computational drug discovery.
- Molecular candidate screening.
- Protein-ligand interaction analysis.
- Quantum computing research.
- Healthcare and medical research.
- Academic and scientific experimentation.

---

## 🔮 Future Scope

- Integration with advanced deep learning models.
- Support for additional biological targets.
- Real quantum hardware integration.
- Large-scale molecular screening.
- Explainable AI for drug candidate predictions.
- Cloud-based deployment and scalability.
- Integration with additional molecular databases.
- Advanced scientific visualization and reporting.

---

## 🌱 Sustainable Development Goal

**SDG 3 – Good Health and Well-being**

The project supports healthcare research by exploring intelligent computational techniques for drug candidate identification and prioritization.

---

## ⚠️ Scientific Disclaimer

This platform is developed for academic and computational research purposes.

The generated results represent computational predictions and candidate prioritization scores. They do not constitute clinical validation, medical advice, or proof of drug efficacy or safety.

Experimental and clinical validation is required before pharmaceutical applications.

---

## 🤝 Acknowledgements

- Team QuadraTech – Collaborative Project Development
- Prof. Monali Tingane – Faculty Mentor
- Rupesh Bhagat – Industry Mentor
- MIT Art, Design & Technology University, Pune
- School of Computing
- ChEMBL, RDKit, Qiskit and AutoDock Vina communities

This repository is a personal portfolio copy of a collaborative final-year engineering project.

---

## 👤 About Me

**Divya Shahaji Thakur**

B.Tech Computer Science and Engineering

Artificial Intelligence and Analytics

Interested in Artificial Intelligence, Machine Learning, Data Science, Quantum Computing and Software Development.

[GitHub Profile](https://github.com/DivyaThakur17)

---

**Team QuadraTech | Final-Year Engineering Project | 2026–2027**
