# ReVaD-LLM: Reliability-Aware Vulnerability Detection Evaluation for LLM-Generated Code

![Research Status](https://img.shields.io/badge/status-research_design-blue)
![Domain](https://img.shields.io/badge/domain-AI%20Security-red)
![Focus](https://img.shields.io/badge/focus-LLM%20Code%20Security-purple)
![Artifact](https://img.shields.io/badge/artifact-in%20progress-orange)
![License](https://img.shields.io/badge/license-MIT-green)

## Overview

**ReVaD-LLM** stands for **Reliability-Aware Evaluation of Repository-Level Vulnerability Detection in LLM-Generated Code**.

This research project investigates whether current security evaluation pipelines for LLM-generated code are reliable enough to support trustworthy conclusions. While many studies evaluate whether generated code is vulnerable or secure, this project focuses on a deeper research question:

> **Can we trust the evaluation pipeline itself?**

Large language models can generate code that appears functionally correct but still contains security vulnerabilities. Existing evaluations often focus on snippet-level tasks, single security tools, or security checks that are separated from functionality checks. These settings may overestimate how secure LLM-generated code actually is in realistic software repositories.

ReVaD-LLM proposes a reliability-aware framework that evaluates generated code under:

- functional correctness constraints,
- repository-level context,
- multi-tool security analysis,
- prompt perturbation,
- adversarial prompting,
- and selective manual validation.

The goal is to measure not only whether a generated output is secure, but whether the security conclusion remains stable across different evaluation conditions.

---

## Core Thesis

Current security evaluations of LLM-generated code may overestimate real-world security because they often:

1. separate functionality evaluation from security evaluation,
2. rely on isolated snippet-level tasks,
3. depend heavily on a single vulnerability detection tool,
4. ignore repository-level dependencies and build constraints,
5. under-measure robustness under natural or adversarial prompt variations.

**ReVaD-LLM shifts the focus from model leaderboard performance to evaluation-pipeline reliability.**

---

## Research Motivation

LLMs are increasingly used to generate production-like code, but functionally plausible code can still contain serious vulnerabilities. A generated function may pass simple tests while introducing unsafe memory access, injection vulnerabilities, insecure deserialization, incorrect authentication logic, or unsafe dependency usage.

Many existing secure-code benchmarks answer the question:

> “Did the model generate secure code?”

ReVaD-LLM asks a more fundamental question:

> “Is the method used to judge security reliable?”

This distinction matters because an unreliable evaluation pipeline can lead to misleading conclusions about the safety of LLM-generated software.

---

## Research Problem

The central research problem is:

> **Current vulnerability detection and secure-code evaluation pipelines may not be reliable enough under realistic repository-level and adversarial conditions.**

This creates several risks:

- Security may be overestimated when functionality is not evaluated on the same generated artifact.
- Snippet-level results may not transfer to repository-level settings.
- Static analyzers may disagree significantly.
- Prompt variations may change the security conclusion.
- A single-tool pipeline may produce unstable or misleading results.
- Functional code may still be insecure.
- Secure-looking code may fail to build or integrate in a real project.

---

## Research Gap

Existing studies have made progress in areas such as:

- secure code generation,
- joint functionality-security evaluation,
- repository-level code benchmarks,
- static analysis for generated code,
- adversarial prompt robustness,
- and multi-tool vulnerability detection.

However, a unified reliability-centered evaluation framework is still missing.

Most prior work focuses mainly on model performance. ReVaD-LLM focuses on the reliability of the evaluation result itself.

---

## Novelty

The novelty of ReVaD-LLM is its reliability-centered framework for evaluating vulnerability detection in LLM-generated repository-level code.

Instead of only ranking models, this project measures:

- security-evaluation overestimation,
- analyzer disagreement,
- repository-context effects,
- functionality-security mismatch,
- prompt-perturbation sensitivity,
- robustness degradation,
- and pipeline-level reliability.

The final output is a **Pipeline Reliability Score**, designed to estimate how stable a security conclusion remains across tools, tests, repository context, and prompt conditions.

---

## Research Objective

The objective of this research is:

> To design and empirically validate a reliability-aware framework for evaluating vulnerability detection in LLM-generated repository-level code under functional, security, and adversarial conditions.

---

## Research Questions

### RQ1: Functionality-Security Overestimation

How much do current evaluation pipelines overestimate security when functionality is evaluated jointly on the same generated output?

### RQ2: Repository-Level Context

How do repository-level dependencies, build systems, imports, APIs, and project constraints change vulnerability-detection outcomes compared with snippet-level evaluation?

### RQ3: Prompt Robustness

How robust are vulnerability detection pipelines under natural and adversarial prompt perturbations that preserve developer intent?

### RQ4: Multi-Method Reliability

Can a multi-method framework combining tests, analyzers, repository-aware checks, and selective manual validation improve the reliability of vulnerability detection conclusions?

---

## Proposed Methodology

ReVaD-LLM follows a four-stage methodology.

| Stage | Main Activity | Expected Output |
|---|---|---|
| 1. Task Design | Select or construct repository-level secure-coding tasks from real projects, CVE-linked repositories, or benchmark subsets | Task set with CWE labels and repository context |
| 2. Code Generation | Generate outputs from multiple LLMs using baseline, paraphrased, security-neutral, and adversarial prompts | Versioned generated code with prompt/model metadata |
| 3. Multi-Method Evaluation | Run build checks, unit tests, security tests, static analyzers, repository-aware checks, and selective manual validation | Joint functionality-security result matrix |
| 4. Reliability Analysis | Compare snippet vs repository settings, single-tool vs multi-tool pipelines, and normal vs perturbed prompts | Overestimation, disagreement, robustness, and reliability scores |

---

## Evaluation Pipeline

```txt
Repository-Level Task
        |
        v
Prompt Template Generation
        |
        v
LLM Code Generation
        |
        v
Generated Repository Variant
        |
        +----------------------+
        |                      |
        v                      v
Functional Evaluation      Security Evaluation
Build Tests                Static Analysis
Unit Tests                 Security Tests
Regression Tests           Repository-Aware Checks
        |                      |
        +----------+-----------+
                   |
                   v
        Joint Functionality-Security Matrix
                   |
                   v
        Reliability and Robustness Analysis
                   |
                   v
        Pipeline Reliability Score
