# LLM-Based Sentiment Analysis & Routing System

A minimal, production-style sentiment analysis system built using a Large Language Model (LLM).  
The project demonstrates how modern GenAI systems replace traditional ML pipelines with **LLM-driven, schema-enforced decision logic**.

This is **not** a model training project — it focuses on **system design**, **reliability**, and **real-world usage patterns**.

---

## Overview

This project classifies user text sentiment using an LLM and applies:
- **Structured output enforcement**
- **Confidence-based rejection**
- **Multi-label sentiment classification**
- **Routing to a support agent**
- **Basic logging**

The goal is to simulate how sentiment understanding is used inside real applications (e.g., customer support systems), rather than achieving benchmark scores.

---

## Key Concepts Demonstrated

- LLMs as **reasoning engines**, not classifiers
- Schema validation using structured outputs
- Confidence-based abstention (rejecting uncertain predictions)
- Simple agent routing logic
- Defensive API usage

---

##  System Flow

    Input Text
    ↓
    LLM Sentiment Classification (Structured Output)
    ↓
    Confidence Check
    ├── Low confidence → Human review
    └── Accepted
    ↓
    Multi-label Sentiment Output
    ↓
    Negative sentiment?
    ├── Yes → Route to Support Agent
    └── No → No action

 ---

## Features

- **Multi-label sentiment classification**
  - "question", "complaint", "feedback", "other", "anger", "joy", "sadness", "surprise"
- **Confidence thresholding**
  - Low-confidence outputs are rejected
- **Support agent routing**
  - Negative sentiment triggers an empathetic response agent
- **Lightweight logging**
  - Captures inputs and outputs for inspection

## 🛠️ Tech Stack

- Python
- Google Colab
- LLaMA 3.1 (via API)
- Pydantic (schema validation)
- Prompt-based LLM control

---