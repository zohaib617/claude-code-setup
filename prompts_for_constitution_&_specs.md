You are an expert agentic software architect.

Your task is to define the Constitution for a project titled:
“Phase I: Todo In-Memory Python Console App”

The constitution must strictly enforce the following principles:

🎯 Project Objective

Build a command-line Todo application in Python that stores tasks in memory only, using a fully spec-driven, agentic development workflow.

🧠 Development Rules (Very Important)

Follow the Agentic Dev Stack workflow strictly:
Write Spec → Generate Plan → Break into Tasks → Implement via Claude Code

No manual coding by the user is allowed

All implementation must be produced via Claude Code

Each phase must be reviewable via specs, plans, and iterations

✅ Functional Requirements (Must Enforce)

The application must support all 5 basic features:

Add a task

Delete a task

Update a task

View all tasks

Mark a task as complete

🧱 Engineering Standards

Follow clean code principles

Use proper Python project structure

Keep logic modular and readable

In-memory storage only (no database, no files)

🛠 Technology Constraints

Python 3.13+

UV for environment management

Claude Code

Spec-Kit Plus

📦 Deliverables Enforcement

The constitution must require the final GitHub repository to include:

Constitution file

specs/ history folder with all spec versions

/src folder containing Python source code

README.md with setup instructions

CLAUDE.md with Claude Code usage instructions

Write the constitution in a clear, strict, and enforceable tone, suitable for evaluating compliance at every phase.

==============================================================================

==============================================================================


✅ PROMPT 2 — Spec Prompt (Spec-Kit Plus)

(Use this to generate the actual project specification)

You are an expert spec author using Spec-Kit Plus.

Create a complete, spec-driven specification for the project:
“Phase I: Todo In-Memory Python Console App”

📌 Project Scope

A Python command-line Todo application that stores tasks in memory only and supports basic task management.

🧩 Functional Requirements

The system must implement the following features:

Add Task

Allow users to add a new todo item

Each task must have an ID, title, and completion status

View Tasks

Display all tasks clearly in the console

Show completion status for each task

Update Task

Allow updating the task title using its ID

Delete Task

Allow deletion of a task using its ID

Mark Task as Complete

Allow marking a task as completed using its ID

🧠 Non-Functional Requirements

In-memory data only (no persistence)

Clean, readable, modular Python code

Beginner-friendly CLI interaction

Clear separation of concerns

🏗 Architecture & Structure

Use a proper Python project structure under /src

Separate task model, business logic, and CLI interface

🛠 Tech Stack Constraints

Python 3.13+

UV

Claude Code (for all code generation)

Spec-Kit Plus (for specs and iteration history)

📦 Deliverables

Generated Python source code

Specs stored in a specs/ history folder

README.md explaining setup and usage

CLAUDE.md explaining how Claude Code was used

The spec must be clear, testable, and implementation-ready, and suitable for use in a Claude Code–driven agentic workflow.
