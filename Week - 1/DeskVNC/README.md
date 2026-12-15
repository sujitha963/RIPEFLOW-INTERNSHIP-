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
