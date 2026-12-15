# AI Laptop Screen Assistant using Agentic AI

## 1. Introduction

As part of my Agentic AI internship at Ripleflow, I explored building an AI-powered laptop assistant that can interact with my own Windows system through natural-language instructions.

The project involved connecting my local system with an AI agent using OpenCode, DeskVNC, and TightVNC.

## 2. Project Objective

To explore how an AI agent can understand user instructions and perform basic desktop operations automatically.

## 3. Technologies Used

- OpenCode – AI agent interface
- DeskVNC – Desktop access and interaction
- TightVNC – Local desktop connection
- MCP (Model Context Protocol) – Connects desktop tools with the AI agent
- Windows 11 – Local operating system

## 4. Implementation

- Installed and configured TightVNC on my Windows system.
- Connected DeskVNC to the local desktop using TightVNC.
- Integrated DeskVNC with OpenCode through MCP.
- Verified the MCP connection and desktop accessibility.
- Used natural-language prompts in OpenCode to give instructions to the AI agent.

## 5. Practical Demonstration

I provided an instruction through OpenCode:

"Open Windows Notepad and type: Hello! My AI laptop assistant is working."

The AI agent accessed my system, opened Notepad, entered the requested text, and captured the screen again to verify the output.

**Result:** Successfully demonstrated AI-driven desktop interaction and automated text entry on my local Windows system.

## 6. Conclusion

This project gave me practical experience with Agentic AI, MCP integration, and desktop automation. It helped me understand how an AI agent can interact with a real computer and perform tasks based on simple natural-language instructions.

# AI Laptop Screen Assistant – System Architecture

## 1. Introduction

The AI Laptop Screen Assistant uses Agentic AI to interact with a local Windows system through natural-language instructions. It connects OpenCode with desktop automation tools using MCP integration.

## 2. Architecture Components

| Component | Responsibility |
|---|---|
| User | Provides instructions in natural language. |
| OpenCode | Processes instructions using an AI model. |
| MCP | Connects the AI agent with desktop tools. |
| DeskVNC | Provides desktop access and interaction. |
| TightVNC | Establishes the local VNC connection. |
| Windows 11 | Executes the requested desktop operations. |

## 3. Overall Architecture Flow

```mermaid

+--------------------------------+
|             USER               |
|                                |
|    Natural Language Prompt     |
+---------------|----------------+
                |
                v
+--------------------------------+
|            OpenCode            |
|                                |
|            AI Agent            |
|       (Hy4 Flash Free)         |
+---------------|----------------+
                |
                v
+--------------------------------+
|        MCP INTEGRATION         |
|                                |
|     DeskVNC MCP Connection     |
+---------------|----------------+
                |
                v
+--------------------------------+
|            DeskVNC             |
|                                |
|     Desktop Access & Control   |
+---------------|----------------+
                |
                v
+--------------------------------+
|       TIGHTVNC CONNECTION      |
|                                |
|       Local VNC Connection     |
+---------------|----------------+
                |
                v
+--------------------------------+
|        WINDOWS 11 SYSTEM       |
|                                |
|        Windows Notepad         |
|                |               |
|                v               |
|         Automated Typing       |
|                |               |
|                v               |
|       Screen Capture & Check   |
+--------------------------------+

```

## 4. System Workflow

1. The user provides an instruction through OpenCode.
2. The AI agent understands the requested task.
3. MCP connects OpenCode with the desktop tools.
4. DeskVNC and TightVNC provide access to the local Windows system.
5. The AI agent opens Notepad and enters the requested text.
6. The screen is captured again to verify the result.

## 5. Practical Outcome

Successfully connected the local Windows system with an AI agent and demonstrated automated Notepad opening and text entry using natural-language instructions.

## 6. Conclusion

The architecture demonstrates how Agentic AI, MCP, and desktop connectivity tools work together to perform basic computer operations automatically. This project provided practical experience in AI-driven desktop automation.

## 7. 0utputs

<img width="1917" height="1010" alt="Screenshot 2026-12-10 095313" src="https://github.com/user-attachments/assets/9713d729-e91d-4f70-a702-1772dd756930" />



<img width="1916" height="1018" alt="Screenshot 2026-12-10 090203" src="https://github.com/user-attachments/assets/72bef596-9ae5-47a7-9997-1b6aa244bab8" />




<img width="442" height="746" alt="Screenshot 2026-12-10 095752" src="https://github.com/user-attachments/assets/7b04cfdb-5a7e-4bcf-8dd6-34269501b938" />




<img width="1917" height="996" alt="Screenshot 2026-12-10 084952" src="https://github.com/user-attachments/assets/f0d7bcdc-9d20-4d8c-a7c3-f0035aec89b5" />




<img width="1917" height="1078" alt="Screenshot 2026-12-10 090146" src="https://github.com/user-attachments/assets/0eed0fbe-035b-4bf2-9cee-c699a0015403" />
