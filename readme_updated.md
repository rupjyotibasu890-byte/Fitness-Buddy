# 🧠 Fitness Buddy – AI-Powered Wellness Assistant

**Fitness Buddy** is a personalized, AI-powered wellness agent built using IBM Watsonx, Granite models, and Retrieval-Augmented Generation (RAG). This assistant helps users create home workout routines, receive simple nutrition guidance, and stay motivated with health tips — all based on trusted sources such as WHO, ICMR, and nutrition PDFs.

> 💡 This project was developed as part of the IBM SkillsBuild Academia Capstone Project 2025.

---

## 📌 Table of Contents

- [🧠 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [🚀 Features](#-features)
- [⚙️ Technologies Used](#️-technologies-used)
- [🗃️ PDF Data Sources](#️-pdf-data-sources)
- [📈 Future Scope](#-future-scope)
- [📸 Screenshots](#-screenshots)
- [📄 License](#-license)

---

## 🧠 Overview

**Fitness Buddy** is a multilingual, smart virtual wellness coach that:
- 🏋️ Recommends personalized home workouts
- 🍎 Suggests simple and balanced meals
- 💬 Motivates users with health quotes and habit tips
- 🔍 Uses PDFs and RAG to retrieve facts from trusted wellness documents

---

## 🎯 Problem Statement

> In a fast-paced world, individuals struggle to maintain consistent fitness and dietary habits due to lack of access to affordable, personalized guidance. Traditional apps are often rigid, expensive, or non-inclusive.

**Fitness Buddy** solves this by providing an AI assistant that:
- Understands user input in natural language
- Fetches answers from health-related PDFs using Retrieval-Augmented Generation (RAG)
- Responds with customized wellness advice in real-time

---

## 🚀 Features

✅ Personalized home workouts  
✅ Easy meal suggestions (based on diet type, goal, or time)  
✅ Motivational and habit-building prompts  
✅ PDF-based knowledge extraction (RAG pipeline)  
✅ Multilingual and voice-ready structure  
✅ Contextual AI responses with IBM Granite

---

## ⚙️ Technologies Used

| Component          | Tool/Library                         |
|-------------------|--------------------------------------|
| AI Model          | IBM Granite (13B or 3B)              |
| Framework         | IBM Watsonx.ai / Agent Lab           |
| Architecture      | ReAct / RAG                          |
| Embeddings        | LangChain + FAISS / OpenAI           |
| Document Parsing  | LangChain PDF loader                 |
| Frontend          | Flask                                |
| Deployment        | IBM Cloud App                        |

---

## 🗃️ PDF Data Sources

| Source                 | Content                        |
| ---------------------- | ------------------------------ |
| WHO Diet Factsheet     | Global health dietary guidance |
| ICMR Indian Diet Chart | Nutrition for Indian adults    |
| NIH Fitness Guides     | Safe workouts for beginners    |
| Mental Health UK       | Motivation and habit-building  |

Add your PDFs in `/pdfs/`, and the agent will use them for answering queries.

---

## 📈 Future Scope

* 🔊 Voice input/output using Speech-to-Text APIs
* 📱 Mobile-friendly version for Android/iOS
* 📈 Weekly progress dashboard with habit tracking
* 🧠 Wearable integration (e.g. Fitbit, Apple Watch)
* 🗣️ Vernacular language support (Hindi, Marathi, Tamil, etc.)
* 💬 Telegram / WhatsApp chatbot deployment

---

## 📸 Screenshots

> ![Welcome](Image/Welcome.png)
> ![Fitness Buddy](Image/Fitness1.png)
> ![Fitness Buddy](Image/Fitness2.png)
> ![Deployment](Image/Deployment.png)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🙌 Credits

Made with 💪 and ☕ by
**Chirag Khatri**
Department of Computer Science, DSEU
For IBM SkillsBuild Academia – 2025 Cohort
