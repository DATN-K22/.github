# LearnAide ☁️🤖

> **An Online Learning and Hands-on Practice Platform for AWS Cloud Computing with Integrated AI Agents**

![HCMUT](https://img.shields.io/badge/HCMUT-Computer_Science-blue?style=flat-square)
![Next.js](https://img.shields.io/badge/Frontend-Next.js-black?style=flat-square&logo=next.js)
![NestJS](https://img.shields.io/badge/Backend-NestJS-e0234e?style=flat-square&logo=nestjs)
![Python](https://img.shields.io/badge/AI_Services-Python-3776AB?style=flat-square&logo=python)
![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900?style=flat-square&logo=amazon-aws)
![Gemini](https://img.shields.io/badge/AI-Vertex_AI_(Gemini)-4285F4?style=flat-square&logo=google)

**LearnAide** is a comprehensive e-learning platform developed as a Capstone Project at Ho Chi Minh City University of Technology (HCMUT). It is designed to help users learn Amazon Web Services (AWS) effectively by combining theoretical course content, automated hands-on cloud sandbox environments, and intelligent AI assistants.

---

## 🌟 Key Features

### 🎓 For Learners
* **Structured AWS Courses:** Access video lectures, reading materials, and quizzes.
* **Automated AWS Sandbox Labs:** Practice directly on the real AWS Management Console. The platform provisions temporary, isolated, and cost-controlled AWS accounts using AWS Innovation Sandbox and AWS STS. Resources are automatically cleaned up after the session.
* **Smart Scheduling:** Create, manage, and track personal learning schedules and study habits.
* **Integrated Payment:** Secure course enrollment and checkout via PayOS.

### 🤖 AI Agent Assistants (Powered by Gemini & Google ADK)
* **Multi-Agent Architecture:** A decentralized AI system communicating via the Model Context Protocol (MCP) and Agent-to-Agent (A2A) protocols.
* **Course & Schedule Helper:** Recommends courses based on user goals and automatically schedules study sessions without schedule conflicts.
* **RAG Knowledge Base:** Chatbot that answers deep technical questions based on course syllabus and materials using Retrieval-Augmented Generation (RAG).

### 🛡️ For Administrators/Instructors
* **Course Management:** Create courses, manage chapters, upload multimedia content to Amazon S3 (supporting multipart upload for large videos).
* **Lab Configuration:** Define IAM Roles, Session Policies, and Lease Templates for secure student cloud practice.
* **Monitoring:** Track student progress, payments, and AWS resource utilization.

---

## 🏗️ System Architecture & Tech Stack

LearnAide is built on a **Service-based Architecture**, balancing scalability and development agility. 

### 💻 Frontend
* **Framework:** Next.js (App Router)
* **Styling:** Tailwind CSS / Custom UI Components
* **State Management:** React Context API & custom hooks

### ⚙️ Backend Services (Node.js)
* **Framework:** NestJS
* **Database:** PostgreSQL (Relational Database) & Redis (Caching & Session Management)
* **Message Broker:** RabbitMQ (Asynchronous tasks)
* **Core Modules:** * `API Gateway`: Request routing and JWT authentication.
    * `IAM Service`: User authentication and role-based access control.
    * `Course Service`: Course logic, quizzes, and AWS Lab Session lifecycle.
    * `Platform Service`: Payment webhooks, media uploads (S3), and core utilities.

### 🧠 AI Services (Python)
* **Frameworks/Tools:** Google Agent Development Kit (ADK), LangChain, LangSmith
* **LLM Engine:** Google Vertex AI (Gemini 2.5 Flash / Pro)
* **Vector Database:** Qdrant (Hybrid search with dense & sparse vectors)
* **Task Queue:** Celery Workers for asynchronous document chunking and vector embedding.

### ☁️ Cloud & DevOps (AWS)
* **Container Orchestration:** Amazon ECS (Fargate) & ECR
* **Networking/CDN:** Application Load Balancer (ALB), Amazon CloudFront, API Gateway
* **Storage:** Amazon S3, Amazon RDS, Amazon ElastiCache
* **CI/CD:** Automated pipelines via GitHub Actions (Zero-downtime rolling updates)

---

## 👥 Contributors

This project was developed by undergraduate students of the **Faculty of Computer Science and Engineering, Ho Chi Minh City University of Technology (HCMUT)**:

* **Đoàn Ngọc Hoàng Sơn** (2212935) - Schedule/search feature, AI Architecture, Agent Design, RAG, User/Course DB Design.
* **Lê Đức Anh Tuấn** (2213772) - Instructor Use Cases, Course Management, UI/UX Wireframing.
* **Trần Nam Sơn** (2212956) - AWS Sandbox Integration, Payment, Video Streaming, CI/CD, Frontend/Backend Development.


---

## 📄 License & Academic Context

This repository represents an academic graduation thesis (Đồ án tốt nghiệp - Học kỳ 252, Năm học 2025-2026). It is intended for educational and demonstrative purposes.