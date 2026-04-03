# 🔍 AI Research Assistant - Spring Boot Application

An AI-powered research assistant built using Spring Boot that leverages LLM APIs (e.g., OpenAI) to generate summaries, insights, and answers based on user queries.

---

## 🚀 Features

- 🤖 AI-powered research and content summarization  
- 📄 Generate insights from user queries  
- ⚡ RESTful APIs for research-based responses  
- 🧩 Clean architecture (controller-service layers)  
- 🔐 Secure API key handling  

---

## 🛠️ Tech Stack

- **Backend:** Java, Spring Boot  
- **AI Integration:** OpenAI / LLM APIs  
- **Build Tool:** Maven  

---

## 📁 Project Structure

```
src/
 ├── controller/
 ├── service/
 ├── config/
 └── resources/
```

---

## ⚙️ Setup Instructions

```bash
git clone <repo-url>
cd research-assistant
./mvnw spring-boot:run
```

Server runs at: http://localhost:8080

---

## 🔧 Environment Variables

```
OPENAI_API_KEY=your_api_key_here
```

---

## 📦 API Overview

| Method | Endpoint | Description |
|--------|----------|------------|
| POST | /api/research | Generate insights/summary |
| GET  | /api/health | Service health |

---

## 🎯 Use Cases

- Research automation  
- Content summarization  
- Knowledge assistant  

---

## 👩‍💻 Author

**Anjali Pandey**

---

