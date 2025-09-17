# 🍎 Nutrition AI Agent

## 📌 Project Details
- **Project Title**: Nutrition AI Agent
- **Course**: Software Engineering
- **Student Name**: Krish Sahu
- **Roll No**: 23CH10035
- **Department**: B.Tech Chemical Engineering, IIT Kharagpur
- **Submission Date**: 17-09-2024

---

## 1. Problem Definition
Students in college often compromise their health due to workload and irregular schedules.  
They forget about calorie needs, nutrition balance, and exercise. This leads to health issues and reduced productivity.  

👉 **Problem Statement**:  
How can we build a system that tracks daily nutrition and activity, then recommends meals/exercises based on preferences (veg/non-veg, allergies) to maintain health balance?

---

## 2. Objectives
- Track calories and nutrition intake.  
- Account for personal preferences (veg/non-veg, dislikes, allergies).  
- Recommend meals/exercises dynamically.  
- Integrate AI Agent with reasoning, memory, and tool use (LangChain + LLM).  
- Deploy as a web application (frontend + backend).  

---

## 3. Feasibility Study
- **Technical Feasibility**: Uses FastAPI, Next.js, LangChain, and open nutrition databases.  
- **Operational Feasibility**: Students and busy individuals can use via browser/mobile.  
- **Economic Feasibility**: Mostly open-source tools → minimal infra cost.  

---

## 4. System Analysis
- **Inputs**: Meal logs (manual entry, barcode scan, image), preferences, activity data.  
- **Processes**: Nutrition DB lookup, deficit calculation, AI planning, recommendation generation.  
- **Outputs**: Recommended meals/exercises, daily dashboard.  

---

## 5. System Design
### 5.1 Architecture Diagram
```mermaid
flowchart TD
    User((User)) -->|Logs Meals / Preferences| Frontend[Next.js Frontend]
    Frontend --> Backend[FastAPI Backend]
    Backend --> Agent[LangChain + LLM Agent Core]
    Agent -->|Queries| NutritionDB[(Nutrition Database)]
    Agent -->|Stores / Retrieves| Memory[(Vector DB: pgvector / Pinecone)]
    Agent -->|Sends Suggestions| Frontend
    Frontend --> User
