# 🧠 TaskForge
**AI Agent that forges project briefs into technical blueprints and structured code**

---

## 🚀 Overview
**TaskForge** is an intelligent, multi-agent system powered by **Google Gemini API** that transforms **high-level project briefs** into **structured technical tasks**, enabling faster and smarter software planning.

The system automatically analyzes the user’s project idea, studies similar architectures, and generates **three well-defined instruction sets**:
1. **Backend Agent Instructions**
2. **Frontend Agent Instructions**
3. **Database Design Instructions**

Each instruction set outlines architecture, naming conventions, communication models, and data schemas — ensuring all sub-agents work cohesively and use consistent data types across the stack.

---

## 🎯 Objective
This project fulfills the challenge requirement:
> *Implement an AI Agent capable of translating high-level project briefs into concrete technical tasks, with specialized sub-agents for frontend, backend, and database workflows.*

TaskForge serves as the **Coordinator Agent**, orchestrating communication between Gemini and sub-agents that handle code generation and review.

---

## 🧩 System Architecture

### **1. Coordinator Agent (Main AI)**
- Accepts a short project brief (e.g., _"Build a task management app with user authentication and sharing"_)
- Sends the brief + system prompt to **Google Gemini API**
- Gemini analyzes:
  - Similar existing solutions and data flows
  - Required APIs, workflows, and storage methods
  - Proper data types, naming conventions, and interfaces
- Gemini outputs three structured instruction blocks:
  - **Backend Instructions**
  - **Frontend Instructions**
  - **Database Instructions**
- These outputs are returned to the user for review or further generation

### **2. Frontend Agent**
- Receives **Frontend Instructions**
- Generates **responsive React components**
- Focuses on:
  - UI/UX design consistency
  - API integration with backend
  - State management and data flow

### **3. Backend Agent**
- Receives **Backend Instructions**
- Generates code for:
  - REST/GraphQL APIs
  - Authentication, validation, and workflow logic
- Ensures code scalability and maintainability

### **4. Database Agent**
- Receives **Database Instructions**
- Suggests optimized schemas
- Ensures consistent data types across front and back ends

---

## 🧠 Gemini Instruction Logic

### **Gemini System Prompt (Core Instruction File)**
Below is the conceptual flow of what Gemini is instructed to do (this will be stored in your markdown/system prompt file):

1. **Understand User Intent**
   - Read the user’s short project description
   - Identify the core purpose and functionality

2. **Analyze Similar Systems**
   - Search patterns from common architectures
   - Study workflows, data structures, and integration models

3. **Generate Structured Instructions**
   - Create 3 distinct prompt blocks: **Backend**, **Frontend**, **Database**
   - Each block must:
     - Be detailed, logically sequenced, and technically sound
     - Use **consistent naming conventions** and **shared data models**
     - Specify function names, API routes, and communication structure
     - Clearly define how data flows across the stack

4. **Return Unified Output**
   - Output all 3 instruction blocks in JSON or Markdown format
   - Ensure clarity, structure, and minimal ambiguity

Example Gemini Output:
```json
{
  "Backend": {
    "Overview": "Handles REST APIs and business logic.",
    "Tasks": [
      "Implement /api/auth route with JWT authentication",
      "Create /api/tasks route with CRUD functionality"
    ]
  },
  "Frontend": {
    "Overview": "Build React components for task list, creation, and sharing.",
    "Components": ["TaskList", "TaskForm", "UserAuth"]
  },
  "Database": {
    "Schema": {
      "User": ["id", "name", "email", "passwordHash"],
      "Task": ["id", "title", "description", "createdBy", "sharedWith"]
    }
  }
}

⚙️ Tech Stack
| Component           | Technology                                           |
| ------------------- | ---------------------------------------------------- |
| **AI Core**         | Google Gemini API                                    |
| **Frontend**        | React + TailwindCSS                                  |
| **Backend**         | Node.js + Express                                    |
| **Database**        | PostgreSQL (or MongoDB)                              |
| **Orchestration**   | Python / Node (for coordination and prompt handling) |
| **Version Control** | GitHub                                               |


🧩 Example Workflow

User enters a short project brief:
"Create an application for a calculator."

The Coordinator sends this brief + system prompt to Gemini.

Gemini processes it and outputs:

Backend Plan: Defines API endpoints and logic.

Frontend Plan: Suggests React component structure.

Database Plan: (For more complex projects) defines schema or state persistence.

User reviews or feeds these structured prompts into respective sub-agents to generate production-ready code.

💻 Local Setup Guide

Clone Repository

git clone https://github.com/pv43770/AI-Agent-TaskForge.git
cd TaskForge


Install Dependencies

npm install  # for Node backend


or

pip install -r requirements.txt  # if using Python orchestrator


Add Gemini API Key
Create .env file:

GEMINI_API_KEY=your_api_key_here


Run the Application

npm run dev


or

python main.py

📦 Folder Structure (Suggested)
TaskForge/
│
├── coordinator/
│   ├── main_agent.py         # Handles input & Gemini communication
│   └── prompt_system.md      # Core Gemini system prompt instructions
│
├── frontend_agent/
│   └── react_generator.py    # Generates React components
│
├── backend_agent/
│   └── api_generator.py      # Generates REST/GraphQL APIs
│
├── database_agent/
│   └── schema_builder.py     # Generates DB schema
│
├── demo/
│   └── demo_video_placeholder.mp4
│
└── README.md

🧭 Roadmap

 Define system architecture

 Implement Coordinator Agent

 Integrate Gemini API

 Build Frontend/Backend Agents

 Add interface for user input

 Generate demo video

 Deploy lightweight version for public testing

📽️ Demo Video (Coming Soon)

The demo will showcase how TaskForge processes a user prompt, communicates with Gemini, and produces detailed instructions for each sub-agent.

📜 License

This project is open for educational and demonstration purposes.
© 2025 TaskForge by Pankaj Varma.
Email : pv43770@gmail.com
Contact : 9372123700
