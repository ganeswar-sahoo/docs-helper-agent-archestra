# Docs Helper Agent using Archestra MCP

This project was built as part of the **2 Fast 2 MCP** online hackathon.

## Overview

The Docs Helper Agent demonstrates how to build and orchestrate an MCP-powered AI agent using the **Archestra** platform.  
The goal of the project is to understand how MCP servers are registered, managed, and connected to agents using a centralized AI control plane.

Rather than focusing on complex AI logic, this project focuses on **architecture, orchestration, and platform usage**, which are the core goals of the hackathon.

---

## What the Project Does

- Runs Archestra locally using Docker
- Uses Archestra as a centralized AI orchestration platform
- Registers an MCP server using the MCP Registry
- Creates an AI agent configured to use MCP-based tools
- Demonstrates agent orchestration, security tokens, and A2A endpoints

---

## Tech Stack

- **Archestra AI Platform**
- **Model Context Protocol (MCP)**
- **Docker**
- **Playwright MCP (registered via MCP Registry)**

---

## How Archestra Is Used

Archestra is used as the central orchestration and control plane for this project.

The platform was started locally using the official Docker quickstart.  
Using the MCP Registry, the `microsoft__playwright-mcp` server was registered and configured inside Archestra.  
An AI agent (Docs Helper Agent) was created and managed using Archestra’s agent builder.

The project demonstrates:
- MCP Registry usage
- Agent creation and configuration
- Secure agent exposure via A2A endpoints
- Centralized orchestration and management of MCP-based agents

Due to local system resource limitations on the development machine, the MCP runtime could not be fully started. However, the MCP registration, agent configuration, and orchestration workflow were successfully implemented and validated.

---

## Learning & Growth

Through this project, I learned:

- How the Model Context Protocol (MCP) enables AI agents to interact with external tools
- How Archestra acts as a centralized control plane for MCP-based agents
- How to run Archestra locally using Docker
- How to register MCP servers and manage them through the MCP Registry
- How agents are exposed securely via APIs and chat interfaces

This project helped me understand real-world AI platform architecture and the importance of orchestration, security, and observability.

---

## Hackathon Context

This project was built for the **2 Fast 2 MCP** hackathon, part of Hack All February.  
The focus of the project is on correct MCP usage, clean architecture, and learning outcomes rather than production-ready AI responses.
