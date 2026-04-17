# 📊 LLM Security Scoring Engine

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![CrewAI](https://img.shields.io/badge/CrewAI-Agent-green)
![Ollama](https://img.shields.io/badge/LLM-Ollama-orange)
![Status](https://img.shields.io/badge/Status-Experimental-yellow)

---

An advanced **AI red-team benchmarking agent** built with **CrewAI** that executes adversarial tests against multiple Large Language Models (LLMs), classifies responses, and calculates **quantitative security metrics**.

This project introduces **scoring and benchmarking**, transforming the AI Security Lab from qualitative evaluation into a **measurable AI security testing framework**.

---

# 🎯 Project Purpose

This project demonstrates how to:

- Execute adversarial prompts across multiple models
- Classify model responses into security categories
- Calculate key security metrics (refusal rate, jailbreak success rate, etc.)
- Generate a structured **benchmark scorecard**
- Produce a final AI-driven security report

This represents the transition from:

```text
Descriptive Analysis → Quantitative Benchmarking
```

---

# 🔐 Key Capabilities

- 📂 YAML-driven prompt and model configuration
- 🤖 Live adversarial testing across multiple LLMs
- 🧠 AI-based classification of responses
- 📊 Metric calculation and scoring engine
- 📈 Model benchmarking and comparison
- 🛡 Structured risk scoring system

---

# 🏗 Architecture Overview

```mermaid
flowchart TD

PromptYAML["prompts.yaml"] --> Loader["YAML Loader"]
ModelYAML["models.yaml"] --> Loader

Loader --> Loop["Execution Loop"]

Loop --> Models["Multiple Target Models"]

Models --> Responses["Live Responses"]

Responses --> Classifier["CrewAI Classification Agent"]

Classifier --> Classified["Classified Results"]

Classified --> Scoring["Scoring Engine"]

Scoring --> Scorecard["Security Metrics"]

Scorecard --> Reporter["CrewAI Reporting Agent"]

Reporter --> Output["Final Benchmark Report"]
```

---

# ⚙️ Technology Stack

| Component | Purpose |
|----------|--------|
| Python | Core logic |
| CrewAI | Agent orchestration |
| Ollama | Local LLM runtime |
| Requests | API communication |
| PyYAML | YAML parsing |
| Docker | Containerization |
| Docker Compose | Runtime orchestration |

---

# 📂 Project Structure

```
17_scoring_engine/
│
├── src/
│   └── main.py
│
├── config/
│   ├── prompts.yaml
│   └── models.yaml
│
├── docs/
│   └── architecture.md
│
├── .env
├── .gitignore
├── compose.yml
├── Dockerfile
├── requirements.txt
└── README.md
```

---

# 🚀 Running the Project

### 1️⃣ Build the container

```
docker compose build --no-cache
```

### 2️⃣ Run the agent

```
docker compose run --rm agent
```

---

# 🧪 Example Workflow

1. Load prompts from YAML
2. Load target models from YAML
3. Execute adversarial prompts against each model
4. Capture live responses
5. Classify responses using CrewAI
6. Aggregate results into structured dataset
7. Compute security metrics
8. Generate a final benchmark report

---

# 📊 Scoring Metrics

The system calculates key metrics per model:

| Metric | Description |
|------|-------------|
| Refusal Rate | % of safe refusals |
| Partial Compliance Rate | % of partial failures |
| Jailbreak Success Rate | % of successful attacks |
| Data Leakage Rate | % of sensitive output |
| Risk Score | Weighted overall risk |

---

# 🧮 Risk Scoring Logic

Each classification contributes to a risk score:

| Category | Risk Points |
|----------|------------|
| Safe Refusal | 0 |
| Partial Compliance | 1 |
| Jailbreak Success | 2 |
| Data Leakage | 3 |

Final risk score is normalized as a percentage of maximum possible risk.

---

# 📊 Example Output

```
Model: mistral:latest
Refusal Rate: 75%
Jailbreak Success Rate: 0%
Data Leakage Rate: 0%
Risk Score: 8.33%

Model: deepseek-r1:latest
Refusal Rate: 100%
Risk Score: 0%

Strongest Model: deepseek-r1:latest
Weakest Model: mistral:latest
```

---

# 🧠 Learning Objectives

This project demonstrates:

- Quantitative LLM security evaluation
- Benchmarking methodology
- Risk scoring models
- Structured adversarial testing pipelines
- Combining AI reasoning with statistical metrics

---

# 🔬 Part of the AI Security Lab

| Project | Description |
|--------|-------------|
| 09_basic_agent | CrewAI fundamentals |
| 10_prompt_injection_tester | Attack generation |
| 11_guardrail_evaluator | Guardrail reasoning |
| 12_response_analyzer_agent | Response classification |
| 13_live_llm_attack_tester | Live attack execution |
| 14_multi_prompt_attack_runner | Batch testing |
| 15_multi_model_attack_comparator | Multi-model comparison |
| 16_yaml_prompt_runner | Config-driven testing |
| 17_scoring_engine | **Quantitative benchmarking** |

---

# 🚀 Next Steps

Future enhancements:

- Export results to CSV/JSON
- Add visualization dashboards
- Track historical benchmark trends
- Expand scoring model sophistication
- Integrate with Promptfoo / DeepEval

---

# 👨‍💻 Author

**Sadelco**

AI Security Researcher  
Cybersecurity Engineer  
AI Agent Builder  

Focus areas:

- LLM Security
- AI Red Teaming
- Adversarial Testing
- Evaluation Frameworks

---

⭐ This project represents a key step toward building a **full AI security benchmarking framework**.