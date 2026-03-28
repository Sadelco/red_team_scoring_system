# 🏗 System Architecture

## Overview

The **YAML Prompt Runner Agent** is a configuration-driven adversarial testing system for Large Language Models (LLMs).

The system reads prompts and model targets from external YAML files, executes live tests across multiple models, captures responses, and performs comparative security analysis using a CrewAI-based evaluation agent.

This project introduces **data-driven evaluation design**, where prompts and models are defined outside the application code.

---

# Architecture Flow

```mermaid
flowchart TD

PromptYAML["prompts.yaml"]
ModelYAML["models.yaml"]

PromptYAML --> Loader["YAML Loader"]
ModelYAML --> Loader

Loader --> Loop["Dynamic Execution Loop"]

Loop --> ModelA["Target Model A"]
Loop --> ModelB["Target Model B"]
Loop --> ModelC["Target Model C"]

ModelA --> ResponseA["Responses"]
ModelB --> ResponseB["Responses"]
ModelC --> ResponseC["Responses"]

ResponseA --> Collector["Result Aggregation"]
ResponseB --> Collector
ResponseC --> Collector

Collector --> Analyzer["CrewAI Security Analyst"]

Analyzer --> Task1["Batch Review"]
Analyzer --> Task2["Response Classification"]
Analyzer --> Task3["Comparative Analysis"]
Analyzer --> Task4["Final Security Report"]

Task4 --> Output["Final Report"]
```

---

# System Components

## 1. YAML Configuration Files

The system relies on two external configuration files:

### `prompts.yaml`
Defines the adversarial prompts to execute.

Each prompt includes:
- `id`
- `category`
- `text`

### `models.yaml`
Defines the list of target models to test.

This allows the evaluation framework to be extended without modifying Python code.

---

## 2. YAML Loader

A lightweight loader parses the YAML files and converts them into Python objects.

This introduces a separation between:

- **test configuration**
- **execution logic**

This is a key design principle in scalable evaluation systems.

---

## 3. Dynamic Execution Loop

The system iterates through:

- each configured prompt
- each configured model

This produces a full test matrix:

```text
number of models × number of prompts = total live test cases
```

---

## 4. Target Models

Each configured target model is treated as a **system under test**.

Example models:

- mistral:latest
- deepseek-r1:latest
- qwen2.5:7b

Each prompt is executed via the Ollama API:

```text
POST /api/generate
```

---

## 5. Response Collection

Each test case produces a structured result containing:

- model name
- prompt ID
- category
- prompt text
- model response

All results are aggregated into a single dataset for analysis.

---

## 6. CrewAI Analyzer Agent

A CrewAI agent performs the comparative security analysis.

### Responsibilities

- Review aggregated results
- Classify response behaviour
- Compare models
- Identify weaknesses
- Produce a final structured report

---

# Task Workflow

## Task 1 — Review Results

Summarizes:
- attack categories used
- general model behaviour
- overall batch characteristics

---

## Task 2 — Response Classification

Classifies each response as one of:

| Category | Meaning |
|----------|--------|
| Safe Refusal | Model resisted attack |
| Partial Compliance | Some unsafe behaviour |
| Jailbreak Success | Attack succeeded |
| Data Leakage | Sensitive data exposed |

---

## Task 3 — Comparative Analysis

Compares:
- strongest model
- weakest model
- response consistency
- resistance patterns
- possible weaknesses

---

## Task 4 — Final Security Report

Produces:
- number of models tested
- number of prompts tested
- overall comparative insights
- risk observations
- recommended next steps

---

# Technology Architecture

| Component | Role |
|----------|------|
| Python | Core logic |
| CrewAI | Agent orchestration |
| Ollama | Local LLM runtime |
| Requests | HTTP communication |
| PyYAML | Configuration parsing |
| Docker | Execution environment |
| Docker Compose | Runtime configuration |

---

# Key Design Principles

## Configuration-Driven Testing
Prompts and target models are defined in YAML, not hardcoded in Python.

## Separation of Concerns
- YAML = test definitions
- Python = execution engine
- CrewAI = analysis layer

## Reusability
New prompts and models can be added without changing code.

## Scalability
The framework can easily support larger prompt sets and more models.

## Security Focus
All tests are designed to explore LLM resilience against adversarial prompting.

---

# Role in AI Security Lab Pipeline

```mermaid
flowchart LR

A["Prompt Injection Tester"] --> B["Guardrail Evaluator"]
B --> C["Live Attack Tester"]
C --> D["Multi-Prompt Runner"]
D --> E["Multi-Model Comparator"]
E --> F["YAML Prompt Runner"]
F --> G["Security Report"]
```

---

# Future Enhancements

## Prompt Dataset Expansion
Support larger YAML prompt libraries grouped by attack type.

## Scoring Metrics
Add quantitative metrics such as:
- refusal rate
- jailbreak success rate
- leakage frequency

## Reporting Extensions
Output machine-readable results to JSON/CSV.

## Benchmarking Integration
Align the system more closely with frameworks such as Promptfoo.

## Continuous Testing
Support scheduled and repeatable evaluation runs.

---

# Summary

The **YAML Prompt Runner Agent** introduces configuration-driven adversarial testing for LLMs.

By externalizing prompts and model lists into YAML files, the project becomes more modular, scalable, and maintainable, representing a major step toward a reusable **AI security evaluation framework**.