# 📚 AI Study Assistant using LangChain + Ollama

A lightweight AI-powered Study Assistant built with **LangChain** and **Ollama** that helps students learn Generative AI concepts through concise, easy-to-understand explanations.

The project demonstrates:

* Prompt Engineering
* LangChain Expression Language (LCEL)
* Local LLM Inference with Ollama
* Structured Prompt Templates
* Reusable AI Study Workflows

---

## 🚀 Features

✅ Runs completely locally using Ollama

✅ Uses LangChain Prompt Templates

✅ Generates concise study notes

✅ Beginner-friendly implementation

✅ No cloud API keys required

---

## 🏗️ Project Architecture

```text
User Query
     │
     ▼
ChatPromptTemplate
     │
     ▼
LangChain Chain
     │
     ▼
Ollama (Llama 3)
     │
     ▼
Bullet Point Explanation
```

---

## 📂 Project Structure

```text
study-assistant/
│
├── common.py
├── study_assistant.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/study-assistant.git

cd study-assistant
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / Mac**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🦙 Install Ollama

Download and install Ollama:

https://ollama.com

Pull Llama 3:

```bash
ollama pull llama3
```

Start Ollama:

```bash
ollama serve
```

---

## ▶️ Usage

```python
study_prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a concise study assistant for Generative AI students."),
    ("human", "Task: {task}\nTopic: {topic}\nReturn the answer in simple bullet points."),
])

study_chain = study_prompt | llm

def study_helper(task: str, topic: str) -> str:
    return study_chain.invoke({
        "task": task,
        "topic": topic
    }).content

print(study_helper(
    "Explain",
    "LangGraph state management"
))
```

---

## 🧠 Example Output

```text
• LangGraph uses a shared state object.

• Nodes read information from the state.

• Nodes can update the state after execution.

• State is passed between graph nodes.

• This allows multi-step AI workflows.

• State helps maintain context throughout execution.
```

---

## 🎯 Learning Outcomes

Through this project you will learn:

* LangChain basics
* Prompt engineering
* LCEL chaining
* Local LLM deployment
* Ollama integration
* Building AI study assistants

---

## 🛠 Tech Stack

* Python
* LangChain
* Ollama
* Llama 3
* Prompt Engineering

---

## 🔮 Future Improvements

* PDF study material summarization
* Quiz generation
* Flashcard generation
* Voice-based learning assistant
* Multi-agent tutor system
* LangGraph workflow integration

---

## ⭐ Why This Project Matters

This project demonstrates practical skills used in modern AI applications:

* Local LLM deployment
* LangChain orchestration
* Prompt engineering
* AI-powered educational tools

A great beginner project for students exploring Generative AI and Agentic AI development.
