# Study Sensei 🎓

**Study Sensei** is an intelligent, automated study companion powered by **n8n**, **Telegram**, **Supabase**, and **generative AI**. It streamlines your learning process 
by transforming raw study materials into structured notes, adaptive quizzes, and comprehensive exams.

---

## 🚀 Features

### 📂 Automated Note Generation
Simply upload a **PDF** file to the Telegram bot. Study Sensei will:
- Extract the text from the document.
- Analyze the content using an LLM (Gemini/OpenAI) to identify key topics and concepts.
- Generate a structured study guide in **Notion** (Summaries, Key Takeaways, Definitions).
- Identify "weak areas" or complex topics for future testing.

### 🧠 Adaptive Quizzes
Target your weak points with generated quizzes:
- **Command:** `/quiz`
- The bot selects concepts you struggle with.
- Generates a custom Multiple Choice Question (MCQ).
- Provides immediate feedback and updates your mastery score in real-time.

### ⏱️ Exam Mode
Simulate a real exam environment:
- **Command:** `/exam`
- Generates a full 10-question exam based on your study materials.
- Questions are curated to mix difficulty levels.
- Delivers questions sequentially via the **Exam Delivery Loop**.
- Provides a final score, pass/fail status, and a performance report.

### 📊 Progress Tracking
Keep track of your learning journey:
- **Command:** `/stats`
- View your total exams taken, average score, and pass rate.
- See a breakdown of "Mastered Topics" vs. "Needs Work".
- Data is persistently stored in Supabase.

### 💬 AI Tutor
- Chat directly with the bot to ask questions or clear doubts.
- The bot acts as a friendly academic tutor, explaining complex concepts simply.

---

## 🛠️ Architecture

This project consists of two main n8n workflows:

1.  **StudySensei (Main Workflow):**
    - Listens for Telegram triggers (`/start`, `/quiz`, `/exam`, file uploads).
    - Orchestrates file processing, finding weak areas, and generating content.
    - Manages the user's interaction flow.

2.  **Exam Delivery Loop:**
    - A specialized sub-workflow designed to handle the stateful process of an exam.
    - Loops through the question queue, handles user answers, and calculates final results.

**Tech Stack:**
- **Workflow Automation:** [n8n](https://n8n.io/)
- **Interface:** [Telegram Bot API](https://core.telegram.org/bots/api)
- **Database:** [Supabase](https://supabase.com/) (PostgreSQL)
- **Knowledge Base:** [Notion](https://www.notion.so/)
- **AI/LLM:** Google Gemini / OpenAI (via LangChain in n8n)

---

## 📋 Prerequisites

Before running this workflow, ensure you have:

1.  **n8n Instance:** A self-hosted or cloud version of n8n.
2.  **Telegram Bot:** Create a bot via `@BotFather` and get the API Token.
3.  **Supabase Project:**
    - Create a project and get the URL and Service Role Key.
    - **Tables Required:** `study_materials`, `study_concepts`, `quiz_state`, `exam_logs`.
4.  **Notion Integration:**
    - Create an internal integration in Notion.
    - Share a Database with the integration user.
5.  **LLM API Key:** Google Gemini or OpenAI API key.

---

## ⚙️ Setup & Installation

1.  **Import Workflows:**
    - Import `StudySensei.json` into n8n.
    - Import `Exam Delivery Loop.json` into n8n.
    - **Note:** Ensure the `Execute Workflow` nodes in `StudySensei` point correctly to the ID of the `Exam Delivery Loop` workflow.

2.  **Configure Credentials:**
    - In n8n, set up credentials for:
        - `Telegram account`
        - `Supabase account`
        - `Notion account`
        - `OpenAi account` (or Google PaLM/Gemini)

3.  **Database Schema (Supabase):**
    Ensure your Supabase tables match the schema expected by the nodes.
    - **`study_materials`**: `chat_id`, `topic_name`, `subject`, `notion_page_id`, `notion_url`.
    - **`study_concepts`**: `chat_id`, `material_id`, `concept_name`, `is_weak_area`, `confidence_score`, `mastery_level`.
    - **`quiz_state`**: `chat_id`, `exam_queue` (JSON), `current_question`, `user_answers` (JSON), `mode` ('quiz'/'exam').
    - **`exam_logs`**: `chat_id`, `score`, `total_marks`, `is_passed`, `percentage`, `correct_answer`, `wrong_answers`.

4.  **Activate:**
    - Toggle `Active` to **On** for both workflows.

---

## 🎮 Usage Guide

1.  **Start:** Send `/start` to the bot.
2.  **Upload:** Drag and drop a lecture PDF. Wait for the "Notes Created!" confirmation.
3.  **Study:** Click the Notion link to read your notes.
4.  **Practice:** Type `/quiz` to take a single adaptive question.
5.  **Test:** Type `/exam` to start a 10-question test.
6.  **Review:** Type `/stats` to see how you are improving.

---

**Happy Learning! 🎓**
