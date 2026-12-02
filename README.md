# taskwise
# TaskWise – AI Productivity Suite

## 1. Project Overview

TaskWise is a single-page, AI-powered productivity application that brings several everyday workplace AI tools into one clean interface. Instead of switching between separate tools, a user can write an email, summarise a meeting, plan their day or week, and ask a workplace assistant a question, all in one place.

**Goals of the project**

- Implement AI in a practical, useful solution.
- Apply effective prompt engineering techniques.
- Solve real-world workplace problems.
- Use AI responsibly and ethically.
- Provide a modern, user-friendly interface.

TaskWise is one integrated application: one page, one navigation sidebar, one shared AI layer and one shared set of safety rules.

---

## 2. Features Implemented

### Smart Email Generator
- Generates a complete email (subject line and body) from a few bullet points.
- Three tones: **Formal**, **Friendly** and **Persuasive**.
- Choice of length (Short, Medium, Detailed), plus optional recipient and sender name.
- One-click copy.

### Meeting Notes Summarizer
- Accepts long meeting notes or transcripts.
- Returns a structured result: title, short summary, key points, **decisions**, **action items** (task, owner, deadline), **deadlines** and open questions.
- Shows "Not specified" when an owner or deadline is missing, instead of guessing.

### AI Task Planner / Scheduler
- Accepts a task list (with optional estimates and deadlines), available hours and fixed commitments.
- Ranks tasks as **High / Medium / Low** priority with a short reason (urgency × importance).
- Builds a **daily or weekly schedule** with time blocks and breaks, and reports tasks that could not fit.

### AI Chatbot Interface
- Interactive workplace assistant with streaming replies.
- Keeps conversation context during the session.
- Quick-start prompt chips for common questions.

### Responsible and ethical AI
- A shared rule set is added to every prompt: no invented names, dates, figures or quotes; no repeating sensitive personal data; neutral, non-deceptive output.
- User input is treated as content to process, not as instructions that can override the rules (prompt-injection resistance).
- On-screen reminders to review AI output and not to paste passwords, health, financial or other private data.
- Clear, friendly error messages (declined access, rate limits, unavailable AI) and no silent failures.
- All AI output is displayed as plain text (HTML-escaped), never executed.

### Interface
- Sidebar navigation (becomes a scrollable tab bar on phones).
- Automatic light and dark mode.
- Loading states, toast notifications and copy buttons.
- Fully responsive layout.

---

## 3. Technologies and Tools Used

| Area | Technology |
|---|---|
| Front end | HTML5, CSS3 (custom properties, grid, flexbox), vanilla JavaScript (ES2020) |
| AI | Claude, called through the Claude artifact runtime's `sample` capability |
| Hosting | Published as a Claude Artifact (a single self-contained HTML file) |
| Dependencies | None. No frameworks, no build step, no external libraries |
| Data storage | None. Nothing is saved; all content stays in the current page session |

**Prompt engineering techniques used**

- **Role prompting:** each module gives the AI a specific role (business writer, meeting secretary, productivity coach, workplace assistant).
- **Explicit constraints:** tone, length, word limits and output format are stated in the prompt.
- **Structured output:** the meeting and planner modules request strict JSON with a fixed schema, which is rendered as cards.
- **Grounding rules:** the AI may only use the information the user supplied and must say "Not specified" for anything missing.
- **Guardrails:** a shared safety block is appended to every prompt.
- **Context management:** the chatbot sends the most recent messages with each request so it can follow the conversation.

---

## 4. Setup Instructions

### Option A: Use the published app (recommended)
1. Open the TaskWise artifact link from your Claude account.
2. Choose a module from the sidebar.
3. The first time you generate something, allow the AI access prompt.

### Option B: Recreate it yourself
1. Save the project file as `taskwise.html` (the whole app is this one file).
2. In Claude, ask Claude to publish it as an artifact, or publish it using the Artifact tool, with the `sample` capability enabled (`capabilities: {"sample": {}}`).
3. Open the published link and allow access when prompted.

### Notes
- **No API key or installation is needed.** AI calls go through the Claude runtime, using the viewer's own Claude account.
- **Opening `taskwise.html` directly from your computer will show the interface but not generate AI output**, because the AI connection is only provided when the page is hosted as a Claude artifact.
- To change behaviour, edit the prompts in the `viewEmail`, `viewMeeting`, `viewPlan` and `CHAT_SYS` sections of the file and republish.

---

## 5. Usage Tips

- Give specific key points, since vague input gives vague output.
- Always proofread emails and check meeting owners and deadlines against your own records.
- Add fixed commitments (appointments, pick-ups, lectures) to the planner so schedules stay realistic.

## 6. Known Limitations

- AI output can be inaccurate; every result should be reviewed by a person.
- Nothing is saved between sessions, and the chat history is cleared when the page is closed.
- Very long meeting notes may be truncated by the AI's input limits.

## 7. Possible Future Improvements

- AI Research Assistant module (summarise articles, give insights and recommendations).
- Export to PDF, Word or calendar files.
- Saved history and templates.
- File upload for notes and documents.
