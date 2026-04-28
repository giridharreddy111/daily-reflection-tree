# 🧠 Daily Reflection Tree (DT Assignment)

## 📌 Overview
This project is a **deterministic decision-tree based reflection system** designed to help users analyze their daily behavior.

Instead of using AI at runtime, the system follows a **structured question flow** where each response leads to a predefined next step, ensuring consistency and reliability.

---

## 🎯 Objective
The goal of this project is to guide users through self-reflection across three key psychological dimensions:

1. **Responsibility (Axis 1)**  
   → Did I take ownership or blame external factors?

2. **Contribution (Axis 2)**  
   → Did I help others or focus only on myself?

3. **Awareness (Axis 3)**  
   → Did I think beyond myself (team/customer)?

---

## 🏗️ System Design

- The system is built as a **decision tree**
- Each node represents:
  - Question
  - Reflection
  - Summary
- Each question has **fixed options (no free text)**
- Each option leads to a **deterministic next node**
- Same inputs → Same outputs (fully predictable system)

---

## 🔄 Flow of the System

1. User starts at the **START node**
2. Answers a sequence of structured questions
3. System branches based on selected options
4. Reflection messages are shown at key points
5. Ends with a **summary of the user's behavior**

---

## 📁 Project Structure
DT-Assignment/
│
├── tree/
│ ├── reflection-tree.json # Main decision tree logic
│ ├── tree-diagram.png # Visual representation of flow
│
├── writeup.md # Detailed explanation of design
├── README.md # Project documentation


---

## 📄 Main Components

### 1. reflection-tree.json
- Core logic of the system
- Contains:
  - Questions
  - Options
  - Branching paths
  - Reflection outputs

### 2. tree-diagram.png
- Visual representation of the entire decision flow
- Designed using PlantUML

### 3. writeup.md
- Explains:
  - Question design
  - Psychological reasoning
  - System approach

---

## 🧩 Key Features

- ✅ Deterministic logic (no randomness)
- ✅ No AI/LLM used at runtime
- ✅ Structured reflection system
- ✅ Multi-level branching
- ✅ Covers 3 behavioral dimensions
- ✅ Easy to extend and modify

---

## 💡 Example Reflection Outputs

- "Strong ownership. Keep this energy."
- "Try helping at least one person tomorrow."
- "High awareness. You think beyond yourself."

---

## 🚀 How to Use

This project is currently designed as a **data-driven decision system**.

To use:
1. Start from `START` node in JSON
2. Select an option from each question
3. Follow the mapped path
4. Observe reflection and summary

(Optional: Can be implemented as CLI or Web app)

---

## 🔮 Future Improvements

- Build CLI or Web-based interface
- Add more branching depth
- Track user history over time
- Improve personalization of reflections

---

## 📚 Learnings

This project helped in understanding:
- Decision tree design
- Structured thinking
- Behavior modeling
- Deterministic systems vs AI systems

---

## ✅ Conclusion

This assignment demonstrates how human behavior and psychology can be translated into a **structured, deterministic system** without relying on AI at runtime.

It emphasizes clarity, consistency, and thoughtful design.

---