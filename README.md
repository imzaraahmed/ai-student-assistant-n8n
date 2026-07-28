🤖 AI Student Assistant Agent

An AI-powered student learning assistant built with n8n that helps students ask academic questions, maintain conversation context, and receive study notes by email.

The assistant uses Google Gemini as its language model and n8n Simple Memory to remember previous messages within a chat session. Students can also request study notes on a topic, which the assistant sends directly to their email using Gmail.

A separate error-handler workflow monitors the main workflow and automatically sends an email alert to the developer whenever the workflow fails.

📌 Features
🤖 AI-powered academic assistance — Answers student questions using Google Gemini.
🧠 Conversation memory — Remembers previous messages within a chat session.
💬 Context-aware follow-ups — Understands follow-up questions using previous conversation history.
📧 Study notes via email — Sends requested study notes to a student's email using Gmail.
🚨 Automatic error handling — Detects workflow failures and sends an alert to the developer.
🔄 Modular workflow design — Uses a separate workflow for error monitoring and notifications.
⚙️ How It Works

When a student sends a message through the n8n chat interface, the Chat Trigger receives the message and session information.

The message is then passed to the AI Agent, which acts as the main coordinator of the workflow. The AI Agent analyzes the student's request and decides how to respond or which connected tool to use.

The AI Agent uses three main components:

Google Gemini Chat Model — Generates AI-powered responses to academic questions.
Conversation Memory — Stores recent conversation history so the assistant can understand follow-up questions.
Gmail Tool — Sends study notes to the student's requested email address.
Example

The student asks:

Explain Newton's second law of motion.

The assistant provides an explanation.

The student can then ask:

Can you explain that more simply?

Because the conversation memory stores previous messages, the assistant understands that "that" refers to Newton's second law.

If the student asks:

Email study notes on this topic to myemail@gmail.com.

The AI Agent uses the Gmail tool to send the study notes to the requested email address.

🏗️ Main Workflow Architecture
AI Student Assistant Agent
Student sends a message
        |
        v
+-----------------------------+
| Chat Trigger                |
| When chat message received  |
+-----------------------------+
        |
        v
+-----------------------------+
| AI Agent                    |
| Main coordinator / brain    |
+-----------------------------+
      |          |          |
      v          v          v
+---------+ +----------+ +----------------+
| Google  | | Convers- | | send_study_    |
| Gemini  | | ation    | | notes          |
| Model   | | Memory   | | Gmail Tool     |
+---------+ +----------+ +----------------+
     |           |              |
     v           v              v
  Answers    Remembers       Emails
  questions  context         study notes
