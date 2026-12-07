# AI Study Buddy (Elevate)

An AI-powered personalized learning and study assistant built to help students streamline concept mastery, revision, and academic productivity through intelligent content generation and cloud-native scalability.

---

## 📌 Project Overview

**AI Study Buddy (Elevate)** was conceptualized, developed, and deployed during a 6-week virtual academic internship in **Generative AI and Cloud Computing** organized by **IBM SkillsBuild** in collaboration with **AICTE** and **CSRBOX / BharatCares** (June 22, 2026 – July 30, 2026).

This repository contains the official project deliverables, including the live demonstration video, presentation deck, and comprehensive technical report.

---

## 📂 Repository Contents

| File | Description |
| :--- | :--- |
| `Demo_Video_Elevate.mp4` | Full walkthrough showcasing core AI features, UI workflows, and live deployment. |
| `PPT_Elevate.pptx` | Executive presentation covering problem statement, system architecture, tech stack, and impact. |
| `Report_Elevate.docx` | Detailed project documentation including methodology, architecture diagrams, and implementation details. |

---

## ✨ Key Features

* **AI-Powered Study Assistance:** Leverages large language models (LLMs) to generate concise explanations, structured notes, and interactive Q&A tailored to student queries.
* **Fast Inference Engine:** Integrates high-speed LLM APIs for near-instantaneous response generation during active study sessions.
* **Modern Responsive Interface:** Built with a clean, student-friendly frontend for seamless access across desktop and mobile devices.
* **Persistent User Data & Authentication:** Managed backend storage for user sessions, study history, and personalized learning progress.
* **Cloud-Native Deployment:** Containerized architecture deployed on AWS for high availability and scalability.

---

## 🛠️ Tech Stack

* **Frontend:** React, Vite
* **Backend:** FastAPI (Python)
* **AI / LLM Integration:** Groq API, Google Gemini API
* **Database & Auth:** Supabase
* **Containerization & Cloud:** Docker, AWS Elastic Beanstalk

---

## 🏗️ System Architecture

```text
[ React + Vite Frontend ]
           │
           ▼
[ FastAPI Backend (Dockerized on AWS Elastic Beanstalk) ]
      │                 │
      ▼                 ▼
[ Groq / Gemini ]   [ Supabase ]
  (LLM Inference)    (Database & Auth)
