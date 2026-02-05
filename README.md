
---


# 🚀 Vibe Coding Portfolio: AI-Driven Development

**University of Tokyo (Matsuo-Iwasawa Lab) - AI Management Course 2026**

Welcome to my portfolio showcasing projects created using **Vibe Coding**—a methodology for software development driven by natural language and Generative AI, rather than manual syntax writing.


---

### 2. Repository Structure (Folder Layout)
Create these folders to organize your work as the course progresses:

```text
/
├── README.md               <-- The main introduction (Copy content below)
├── 01_basics/              <-- For Session 1 output (Feb 5)
│   ├── simple_scripts.py
│   └── session_notes.md
├── 02_automation/          <-- For Excel/Google Apps Script tasks
│   ├── spreadsheet_macros.js
│   └── prompt_history.md   <-- Crucial: Show HOW you asked the AI
├── 03_web_apps/            <-- For Session 2 (Feb 26) - AI Studio tools
│   ├── index.html
│   └── app_logic.js
└── prompt_library/         <-- A collection of your best prompts
    └── master_prompts.md
```


## 📖 About This Project
This repository documents my progression through the specialized "Skills Sessions" led by guest speaker **Iketomo** during the 2026 AI Management Course. 

The goal is to demonstrate how non-engineers can bridge the gap between idea and implementation using tools like Google Gemini, AI Studio, and NotebookLM.

**Core Philosophy:** 
> "Moving from 'Outsourcing' to 'Self-Implementation' using AI as a partner."

## 🛠️ Stack & Tools
Instead of a traditional tech stack, I utilize an AI-First stack:
*   **Primary Interface:** Google Gemini (Advanced) & Google AI Studio
*   **Knowledge Base:** Google NotebookLM
*   **Target Outputs:** Python, Google Apps Script (GAS), HTML/JS, Excel VBA
*   **Methodology:** Iterative Prompt Engineering (Vibe Coding)

## 📂 Project Roadmap

### Level 1: Foundations (Session 1 - Feb 5, 2026)
*Focus: Understanding the syntax of natural language coding.*
- [ ] **Data Visualization Tool:** Generating Python scripts to visualize CSV data.
- [ ] **Concept PoCs:** Rapid prototyping of business ideas using Gemini.

### Level 2: Automation & Efficiency (Session 2 - Feb 26, 2026)
*Focus: Practical business applications and workflow automation.*
- [ ] **Google Apps Script (GAS):** Automating Gmail and Sheets workflows.
- [ ] **Excel Macros:** Complex data processing automation without writing manual VBA.
- [ ] **Web Utilities:** Creating single-page tools using Google AI Studio artifacts.

## 🧠 "Vibe" Logs (Prompt Engineering)
A key part of Vibe Coding is the quality of instructions given to the AI. inside the `prompt_library` folder, I document the specific prompts used to generate complex results, following the course's "7-Level Roadmap."

**Example Vibe Workflow:**
1.  **Define Intent:** Clearly state the business goal.
2.  **Contextualize:** Feed relevant data/structure to Gemini.
3.  **Iterate:** Refine code through conversational debugging.
4.  **Deploy:** Implement the solution.

## 🔗 Credits & References
*   **Course:** University of Tokyo, Matsuo-Iwasawa Lab (AI Management 2026)
*   **Instructor:** Iketomo (Guest Speaker)
*   **Methodology:** Vibe Coding

---
*Created by Khaled Hamed*
*Last Updated: February 5, 2026*
```

---

### 4. How to document a specific project (The "Vibe Log")

Since you aren't writing the code manually, your "skill" is the prompt. When you upload a script (e.g., inside `02_automation`), create a `prompt_log.md` file next to it.

**Example `prompt_log.md` template:**

```markdown
# Project: Automated Invoice Generator (GAS)

### 🎯 Objective
Create a Google Apps Script that automatically reads a Google Sheet and sends PDF invoices via Gmail.

### 🤖 Vibe Coding Process

**Step 1: The Setup Prompt**
> "I act as a project manager. You are an expert Google Apps Script developer. I have a Google Sheet with columns: 'Name', 'Email', 'Amount', 'Status'. Please write a script that iterates through rows where Status is 'Pending', generates a PDF invoice, and emails it to the address in the 'Email' column."

**Step 2: The Refinement (Debugging)**
> "The script works, but the PDF formatting looks messy. Please use HTML/CSS within the script to make the invoice look professional, with a blue header and a table for the items."

**Step 3: Final Output**
* [Link to the generated code file]

### 💡 Learnings
*   Gemini handles `.map` functions better if you specify the data structure upfront.
*   "Vibe Coding" requires clear instructions on error handling.
```
