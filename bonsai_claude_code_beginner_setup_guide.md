# Bonsai + Claude Code — Complete Beginner Setup Guide

This guide explains how to set up **Bonsai CLI** and use it with **Claude Code** in your terminal, step by step. It is written for complete beginners.

---

## What is Bonsai?

Bonsai is a free CLI tool that allows you to run **Claude Code** using free, high‑quality AI coding models behind the scenes. You do not need to manage API keys or choose models manually.

---

## Important Note (Before You Start)

- Bonsai **cannot be directly added** as a provider inside a Claude Code Router (CCR) config file.
- Bonsai works by **starting Claude Code itself** and routing requests internally.
- You can use **SpecifyPlus normally** inside a Bonsai‑powered Claude Code session.

---

## System Requirements

Make sure the following are installed on your system:

- **Node.js v18 or later**
- **Git**

Check versions:

```bash
node -v
git --version
```

---

## Step 1 — Install Bonsai CLI

Install Bonsai globally using npm:

```bash
npm install -g @bonsai-ai/cli
```

Verify installation:

```bash
bonsai --version
```

---

## Step 2 — Login to Bonsai

Authenticate Bonsai using your browser:

```bash
bonsai login
```

- A browser window will open
- Log in using Google or GitHub
- Return to the terminal after successful login

No API key setup is required.

---

## Step 3 — Start Claude Code Using Bonsai

Launch Claude Code with Bonsai:

```bash
bonsai start claude
```

This command:
- Starts the Claude Code interface
- Automatically connects to free AI models
- Requires no model or provider configuration

---

## Step 4 — Navigate to Your Project Directory

Move into your project folder:

```bash
cd your-project-folder
```

---

## Step 5 — Initialize SpecifyPlus

Initialize SpecifyPlus in the project:

```bash
specifyplus init .
```

During setup:
- Select **Claude** as the AI agent
- Select your preferred shell (PowerShell / Bash)

---

## Step 6 — SpecifyPlus Workflow (Inside Claude Code)

Use the following slash commands in order:

### 1. Project Constitution

```text
/sp.constitution
```
Defines project rules, constraints, and principles.

---

### 2. Project Specification

```text
/sp.specify
```
Defines what needs to be built.

---

### 3. Implementation Plan

```text
/sp.plan
```
Creates a step‑by‑step execution plan.

---

### 4. Task Breakdown

```text
/sp.tasks
```
Generates small, actionable tasks.

---

### 5. Implementation

```text
/sp.implement
```
Starts writing and modifying the actual code.

No additional arguments are required with this command.

---

## How Bonsai Fits with Claude Code Router (CCR)

- Bonsai does **not** act as a CCR provider.
- Bonsai already performs routing internally.
- For full model‑routing control, CCR should be used with providers like Qwen or OpenRouter instead.

---

## Summary

- Install Bonsai CLI
- Log in once
- Start Claude Code via Bonsai
- Initialize SpecifyPlus
- Follow the Spec‑Driven Development workflow

This setup provides a free, beginner‑friendly way to use Claude Code for real projects without manual model configuration.

