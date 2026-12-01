
<div align="center">

# 💊 MedRemind+

### Smart Medication Management & NLP-Powered Symptom Assessment

A local-first healthcare technology platform integrating Full-Stack Development, Big Data Analytics and Natural Language Processing.

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Hadoop](https://img.shields.io/badge/Apache_Hadoop-FFCC00?style=for-the-badge&logo=apachehadoop&logoColor=black)
![Hive](https://img.shields.io/badge/Apache_Hive-FDEE21?style=for-the-badge&logo=apachehive&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

[Overview](#-overview) •
[Features](#-key-features) •
[Architecture](#-system-architecture) •
[Installation](#-getting-started) •
[Testing](#-testing)

</div>

---

## 📌 Overview

**MedRemind+** is a full-stack healthcare technology prototype designed to simplify medication management and provide preliminary symptom assessments using Big Data and Natural Language Processing.

The platform enables users to manage medication schedules, receive automated reminders, track symptom history and explore possible symptom associations through a locally hosted NLP engine.

Unlike conventional cloud-dependent symptom checkers, MedRemind+ integrates **Apache Hadoop, Apache Hive, TF-IDF and Cosine Similarity** to retrieve and analyze medical text records without relying on external AI APIs.

The system also implements a fallback mechanism that allows symptom assessment to continue when the Big Data infrastructure is unavailable.

> Developed as a B.Tech engineering project demonstrating the practical integration of software engineering, Big Data processing and NLP.

---

## 📊 Project Highlights

| Component | Implementation |
|---|---|
| Medical Dataset | 1,200 symptom-disease records |
| Big Data Storage | Hadoop Distributed File System (HDFS) |
| Data Retrieval | Apache Hive and HiveQL |
| NLP Engine | TF-IDF and Cosine Similarity |
| Authentication | JWT and bcrypt |
| Database | SQLite |
| Data Processing | Hadoop Streaming and MapReduce |
| Infrastructure | Docker and Docker Compose |
| External AI Dependency | None in the primary NLP pipeline |

---

## ✨ Key Features

### 🔐 User Authentication & Privacy

- Secure user registration and login.
- Password hashing using bcrypt.
- JWT-based authentication.
- Individual medication schedules and symptom history.
- User-specific data isolation.

### 💊 Medication Management

- Add, edit, view and delete medications.
- Configure medication dosage and scheduled time.
- Maintain personalized medication notes.
- Manage daily medication routines through a responsive interface.

### 🔔 Automated Medication Reminders

- Real-time browser-based reminder system.
- Visual alerts and audio notifications.
- Scheduled medication tracking while the application is active.

### 🧠 NLP-Powered Symptom Assessment

- Accepts natural language symptom descriptions.
- Performs tokenization and stopword removal.
- Normalizes symptom synonyms.
- Retrieves relevant medical records using HiveQL.
- Applies TF-IDF vectorization and Cosine Similarity.
- Identifies possible related conditions based on text relevance.
- Reports insufficient evidence when appropriate.

### 🚨 Clinical Safety & Red-Flag Detection

- Identifies predefined high-risk symptom patterns.
- Prioritizes urgent safety guidance.
- Suppresses condition suggestions during emergency scenarios.
- Provides guidance on when to seek professional medical assistance.

### 📋 Structured Assessment

Each symptom assessment contains four sections:

1. **Symptom Assessment** — Summary of the reported symptoms.
2. **Possible Related Condition** — Relevant condition association or insufficient evidence.
3. **What You Can Do Now** — General self-care guidance.
4. **When to Seek Medical Help** — Routine and urgent warning signs.

### 📈 Symptom History

- Maintains previous symptom assessments.
- Records reported severity and assessment dates.
- Stores recommendations for future reference.
- Provides interactive symptom suggestions to refine user input.

### ⚡ Fault-Tolerant Architecture

- Automatically switches to local CSV-based retrieval when Hadoop or Hive is unavailable.
- Maintains core symptom assessment functionality without the Big Data container.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | Node.js, Express.js |
| Database | SQLite3 |
| Authentication | JWT, bcryptjs |
| Big Data | Apache Hadoop 3.1.0, Apache Hive 3.1.3 |
| Distributed Storage | HDFS |
| Data Processing | Python, Hadoop Streaming, MapReduce |
| Natural Language Processing | TF-IDF, Cosine Similarity, Tokenization |
| Infrastructure | Docker, Docker Compose |
| Query Language | HiveQL, SQL |
| Optional Backend | Java 17, Spring Boot, Maven, JPA |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User Interface] <-->|REST API and JWT| B[Node.js and Express Server]

    B <--> C[(SQLite Database)]
    B --> D[Symptom Processing Engine]

    D --> E[Apache Hive]
    E --> F[(Hadoop HDFS)]

    D -. CSV Fallback .-> G[(Local Medical Dataset)]

    E --> H[TF-IDF and Cosine Similarity]
    G --> H

    H --> I[Clinical Guidance and Safety Triage]
    I --> B
```

### Architecture Components

- **Presentation Layer:** Responsive browser-based user interface.
- **Application Layer:** Express.js REST API for authentication, medication management and symptom assessment.
- **Persistence Layer:** SQLite database for users, medications and assessment history.
- **Big Data Layer:** Dockerized Hadoop and Hive infrastructure for medical record storage and retrieval.
- **Intelligence Layer:** Custom NLP engine for symptom processing and similarity scoring.
- **Safety Layer:** Rule-based emergency detection and structured guidance.

---

## 🧠 NLP Processing Pipeline

```mermaid
flowchart TD
    A[User Symptom Input] --> B[Text Preprocessing]
    B --> C[Tokenization]
    C --> D[Stopword Removal]
    D --> E[Symptom Normalization]
    E --> F[Medical Case Retrieval]
    F --> G[TF-IDF Vectorization]
    G --> H[Cosine Similarity Scoring]
    H --> I{Safety and Relevance Check}
    I -->|Emergency| J[Urgent Safety Alert]
    I -->|Relevant Match| K[Structured Assessment]
    I -->|Low Similarity| L[Insufficient Evidence]
    J --> M[User Interface]
    K --> M
    L --> M
```

### How It Works

1. The user enters symptoms, severity and duration.
2. The frontend sends a POST request to `/symptom-to-medicine`.
3. The backend extracts and normalizes symptom keywords.
4. Apache Hive retrieves relevant records from the medical dataset stored in HDFS.
5. The NLP engine converts text into TF-IDF vectors.
6. Cosine Similarity ranks the retrieved medical records.
7. Safety rules prioritize emergency symptoms over condition suggestions.
8. The system generates a structured assessment.
9. The assessment is displayed and stored in the user's history.

### NLP Techniques Implemented

| Technique | Purpose |
|---|---|
| Tokenization | Splits input text into individual tokens |
| Stopword Removal | Removes unnecessary words |
| Synonym Normalization | Standardizes related symptom terms |
| TF-IDF | Measures the relative importance of words |
| Cosine Similarity | Measures similarity between symptom descriptions |
| Threshold Filtering | Rejects low-relevance condition matches |
| Rule-Based Triage | Identifies predefined emergency symptom patterns |

---

## 📂 Project Structure

```text
MedRemind_Updated/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── backend/
│   ├── server.js
│   ├── dataset.csv
│   ├── package.json
│   ├── .env.example
│   ├── Dockerfile
│   ├── test_assessment_scenarios.js
│   │
│   ├── bigdata/
│   │   ├── Dockerfile
│   │   ├── entrypoint_bigdata.sh
│   │   ├── hdfs_hive_setup.sh
│   │   ├── init_hive.sql
│   │   ├── hive_service.js
│   │   ├── mapper.py
│   │   ├── reducer.py
│   │   ├── mapreduce_run.sh
│   │   ├── core-site.xml
│   │   ├── hdfs-site.xml
│   │   └── hive-site.xml
│   │
│   └── nlp/
│       ├── index.js
│       ├── guidanceLibrary.js
│       └── test_nlp.js
│
├── springboot-backend/
│   ├── pom.xml
│   └── src/
│
├── docker-compose.yml
├── database.sql
├── DOCKER_GUIDE.md
├── SPRINGBOOT_SETUP.md
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Ensure the following tools are installed:

- Node.js v18 or higher
- npm
- Git
- Docker Desktop with WSL2 integration
- Java 17 and Maven (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/Kari0108/MedRemind_Updated.git
cd MedRemind_Updated
```

### 2. Configure Environment Variables

Navigate to the backend directory:

```powershell
cd backend
copy .env.example .env
```

Configure the `.env` file:

```env
PORT=3000
JWT_SECRET=replace_with_a_long_random_secret
```

> Use a unique and secure JWT secret. Never commit your `.env` file to GitHub.

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Application

```bash
node server.js
```

The SQLite database is automatically initialized when the application starts.

### 5. Access the Application

Open your browser and visit:

```text
http://localhost:3000
```

Create an account or log in to start using MedRemind+.

---

## 🐘 Big Data Setup

MedRemind+ uses a single-node Docker environment containing Apache Hadoop and Apache Hive.

### 1. Start the Docker Container

From the project root directory:

```bash
docker compose up -d
```

Verify the container status:

```bash
docker ps --filter "name=medremind-bigdata"
```

### 2. Initialize Hadoop and Hive

```bash
docker exec -it medremind-bigdata bash /app/hdfs_hive_setup.sh
```

This script performs the following operations:

- Creates the required HDFS directories.
- Uploads the medical dataset into HDFS.
- Initializes the Hive database.
- Creates the external medical records table.

### 3. Verify the Dataset

```bash
docker exec medremind-bigdata beeline -u "jdbc:hive2://localhost:10000/medremind" -n root --showHeader=false --outputformat=tsv2 -e "SELECT count(*) FROM raw_medical_cases;"
```

Expected output:

```text
1200
```

### 4. Run the MapReduce Job

```bash
docker exec -it medremind-bigdata bash /app/mapreduce_run.sh
```

The Hadoop Streaming job calculates symptom keyword frequencies using Python-based mapper and reducer scripts.

Output directory:

```text
/medremind/medical_cases/output_symptom_freq
```

### 5. Stop or Restart the Container

```bash
docker stop medremind-bigdata
```

```bash
docker start medremind-bigdata
```

---

## 🌐 Application Services

| Service | Port | Description |
|---|---|---|
| Express Server | 3000 | Web application and REST API |
| HDFS NameNode | 9870 | Hadoop Web UI |
| HDFS RPC | 9000 | Hadoop filesystem communication |
| HiveServer2 | 10000 | JDBC query interface |
| Hive Web UI | 10002 | Hive service monitoring |

---

## 🔌 API Overview

The Node.js backend provides REST API functionality for:

- User registration and authentication.
- Medication creation, retrieval, modification and deletion.
- Symptom assessment.
- Assessment history management.

### Symptom Assessment Endpoint

```http
POST /symptom-to-medicine
```

The endpoint processes symptom descriptions through the Big Data retrieval and NLP similarity pipeline before returning a structured assessment.

---

## 🧪 Testing

### NLP Unit Tests

Run standalone NLP tests from the project root:

```bash
node backend/nlp/test_nlp.js
```

The tests cover:

- Text preprocessing.
- Symptom normalization.
- NLP edge cases.

### Clinical Assessment Scenario Tests

Ensure the backend server is running before executing:

```bash
node backend/test_assessment_scenarios.js
```

The scenario suite covers:

- Mild symptom scenarios.
- Moderate symptom scenarios.
- Emergency red-flag detection.
- Insufficient evidence scenarios.

---

## 🔒 Security & Privacy

MedRemind+ incorporates the following security practices:

- Password hashing using bcrypt.
- JWT-based user authentication.
- User-specific medication and assessment records.
- Environment-based secret configuration.
- Local symptom processing without external AI API dependency.

These features are part of the academic prototype and do not represent a claim of production-grade security or healthcare regulatory compliance.

---

## 📚 Dataset

The project uses the **Symptom2Disease Dataset**, a medical text benchmark containing 1,200 symptom descriptions and associated condition labels.

| Field | Description |
|---|---|
| id | Unique record identifier |
| label | Associated condition |
| text | Natural language symptom description |

The dataset is stored in both local CSV format and Hadoop HDFS, enabling Big Data retrieval and fallback processing.

**Source:** Symptom2Disease dataset, available on Kaggle.

The original project documentation identifies the dataset license as CC0. Verify the original dataset listing and licensing terms before redistribution.

---

## 🎯 Engineering Concepts Demonstrated

- Full-Stack Web Development
- RESTful API Design
- Natural Language Processing
- Information Retrieval
- Big Data Analytics
- Hadoop Distributed File System
- HiveQL Query Processing
- MapReduce Programming
- Database Management
- Authentication and Authorization
- Docker Containerization
- Fault-Tolerant System Design
- Software Testing and Debugging

---

## 🔮 Future Enhancements

- [ ] Mobile application support.
- [ ] Push notifications for medication reminders.
- [ ] Multilingual symptom assessment.
- [ ] Expanded medical dataset coverage.
- [ ] Advanced NLP models and semantic search.
- [ ] Medication adherence analytics dashboard.
- [ ] Multi-node Hadoop deployment.
- [ ] Improved accessibility and user experience.
- [ ] Automated CI/CD pipeline.
- [ ] Cloud deployment support.

---

## ⚠️ Limitations & Disclaimer

MedRemind+ is an academic engineering prototype intended for educational and demonstration purposes.

- Symptom assessments are based on text similarity and predefined guidance rules.
- The system is not a clinically validated diagnostic tool.
- The dataset has limited medical condition coverage.
- Hadoop and Hive operate in a single-node environment.
- Browser-based reminders depend on the application remaining active.

**MedRemind+ does not replace professional medical advice, diagnosis or treatment. Always consult a qualified healthcare professional for medical concerns.**

---

## 🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a pull request.

---

<div align="center">

### 💊 MedRemind+

**Full-Stack Development × Big Data × Natural Language Processing**

*Building technology for smarter healthcare management.*

⭐ If you find this project interesting, consider starring the repository!

</div>
