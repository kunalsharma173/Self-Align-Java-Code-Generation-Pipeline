# Self Align Java Code Generation Pipeline

A multi-stage, self-aligning instruction generation and validation pipeline for Java code, inspired by BigCode's StarCoder2 framework.

## 📌 Overview
This project demonstrates the ability of large language models (LLMs) to iteratively generate, refine, and validate Java programming tasks using a self-alignment approach.

---

## 🧩 Pipeline Structure

### ✅ Step 1: Seed Gathering (S)
- Java method-level extraction using [Tree-sitter](https://tree-sitter.github.io/)
- Seed 3 dataset created from Stack v2 dataset
- Stored in JSONL format

### 🔄 Step 2: Transformation Phases
- **S → C**: Generate concise code snippets with docstrings
- **C → I**: Convert code into instruction-based prompts
- **I → R**: Model generates responses (Java solutions) using LLM (StarCoder2 via vLLM)

### 🧪 Step 3: Self-Validation
- Execute model responses in sandboxed environment
- Compare output with expected results
- Evaluation run on 50 samples → **26 passed** (52% success)


