# 🗳️ Poll Automation System

**An AI-powered polling backend: describe a poll in plain English, let an LLM draft and check it, and let automation run it.**

![Java](https://img.shields.io/badge/Java-25-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F)
![Spring AI](https://img.shields.io/badge/Spring%20AI-LLM%20integration-6DB33F)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-4169E1)
![Claude](https://img.shields.io/badge/Claude-MCP-D97757)
![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-black)

> Developed as part of the **ViBe** project during my internship at **IIT Ropar**.

---

## ✨ AI Features

| Feature | What it does |
|---|---|
| 🪄 **AI Poll Generator** | Turns "poll the team about Friday's outing" into a question, options and schedule you can review before saving |
| 🔍 **Poll Quality Checker** | Flags leading questions, overlapping options and missing choices, and suggests a rewrite |
| 📊 **Results Insights** | Explains vote counts in plain English and says when there are too few votes to draw a conclusion |
| 💬 **Poll Assistant Chatbot** | Creates, closes and looks up polls from natural-language requests using tool calling |
| 🧠 **Comment Analysis** | Groups voter comments into themes and sentiment |
| 🔌 **MCP Server** | Lets Claude create and query polls directly from the Claude desktop app |
| ⏱️ **Automation** | Opens and closes polls on schedule and writes a summary when each one ends |

## 🏗️ Architecture

```mermaid
flowchart LR
    U[User] --> API[REST API]
    C[Claude Desktop] -->|MCP| MCP[MCP Server]
    API --> S[Service Layer]
    MCP --> S
    SCH[Scheduler] --> S
    S --> DB[(PostgreSQL)]
    S --> AI[Spring AI]
    AI --> LLM[Ollama local model]
    AI -.optional.-> CL[Claude API]
```

## 🧩 LLM Engineering

- **Structured output:** model responses are mapped to typed Java objects, validated, and retried when malformed.
- **Versioned prompts:** prompts live in their own files, separate from the business logic.
- **Grounded answers:** summaries are generated only from vote data read from the database.
- **Prompt-injection defence:** voter comments are treated as untrusted data, never as instructions.
- **Human in the loop:** AI-drafted polls are reviewed before they are published.
- **Provider-independent:** runs free on a local Ollama model and can switch to the Claude API by configuration.
- **Testable:** AI features are tested against a mocked model, so tests need no network or API key.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 25 |
| Framework | Spring Boot 4.1, Spring AI |
| AI | Ollama, Claude, Model Context Protocol (MCP) |
| Database | PostgreSQL, Spring Data JPA |
| Build | Maven |

## 🔗 API Reference

All paths are under `http://localhost:8085/api`.

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/polls` | Create a poll |
| `GET` | `/polls` | List polls |
| `GET` | `/polls/{id}` | Get a poll |
| `PUT` | `/polls/{id}` | Update a poll |
| `DELETE` | `/polls/{id}` | Delete a poll |
| `POST` | `/votes` | Cast a vote, with an optional comment |
| `GET` | `/polls/{id}/results` | Vote counts per option |
| `POST` | `/ai/polls/draft` | Draft a poll from a prompt |
| `POST` | `/ai/polls/review` | Check a poll's quality |
| `GET` | `/ai/polls/{id}/insights` | Plain-English results summary |
| `GET` | `/ai/polls/{id}/comments` | Comment themes and sentiment |
| `POST` | `/ai/chat` | Talk to the poll assistant |

Creating, updating and deleting polls requires the organiser API key. Duplicate votes are blocked.

### Example

```bash
curl -X POST http://localhost:8085/api/ai/polls/draft \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Ask the team where to go for Friday lunch"}'
```

## 🚀 Getting Started

**Prerequisites:** JDK 25, PostgreSQL and [Ollama](https://ollama.com).

1. Create a PostgreSQL database named `pollautomationDB`.
2. Set your database username and password in `src/main/resources/application.properties`.
3. Download a local model and set the same name in the Spring AI configuration:

   ```bash
   ollama pull qwen2.5:7b
   ```

4. Start the application:

   ```bash
   ./mvnw spring-boot:run
   ```

## 🤖 Built with AI-Assisted Coding

I used **Claude Code** for planning and development, reviewing and testing the changes it generated.

## 👤 Author

**Shardool Pandey**
