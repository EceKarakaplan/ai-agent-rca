# 🔍 Root Cause Analysis in CI/CD Pipelines Using a Large Language Model Agent

This repository contains my bachelor's thesis:

**"Root Cause Analysis in CI/CD Pipelines Using a Large Language Model Agent"**

completed at the **University of Tübingen** in the **Computational Linguistics** program.

---

## 📄 Overview

This thesis investigates the use of **Large Language Model (LLM)-based agents** for automated root cause analysis of **Continuous Integration and Continuous Delivery/Deployment (CI/CD) pipeline failures**.

It explores how an AI agent can assist software engineers in diagnosing pipeline failures by accessing external diagnostic resources, including pipeline logs, technical documentation, and source code repositories.

Additionally, the study examines whether providing the agent with **engineers' diagnostic comments from past incidents** improves the quality of its root cause analyses.

---

## 🤖 Agent Architecture

The agent was developed following the **ReAct (Reasoning and Acting)** framework, and implemented with **LangChain** and **Deep Agents**.

The architecture combines the LLM's reasoning capabilities with tools that provide access to different resources:

- **Concourse Log Retrieval:** Retrieves pipeline logs to identify failing tasks and error messages.
- **Knowledge Base Search:** Searches technical documentation, platform architecture, known issues, and troubleshooting guides.
- **GitHub Tools:** Provides access to repository structures, source code, code searches, commits, and commit diffs.
- **Historical Incident Retrieval:** Retrieves similar past incidents and their associated diagnostic comments.

