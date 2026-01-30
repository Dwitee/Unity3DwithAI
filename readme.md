# 🤖 Smart Robot NPC — ML for Games (Unity + Sentis)

This repository contains a Unity demo showcasing a **smart NPC robot** that understands player text input and selects actions using a **sentence similarity transformer model**, running **fully on-device** inside Unity.

This project is implemented by following **Hugging Face – Machine Learning for Games**  
**Unit 1: “Make the Demo”**

Official tutorial reference:  
https://huggingface.co/learn/ml-games-course/unit1/make-demo

---

## 🎯 What This Project Demonstrates

- Natural language text input from the player
- Transformer-based tokenization in **C#**
- Sentence similarity for intent detection
- Fully local ML inference using **Unity Sentis**
- Action selection via cosine similarity
- NPC behavior driven by a **Finite State Machine (FSM)**
- No Python, no server, no cloud APIs

---

## 🧠 High-Level Architecture

Player Text Input
↓
Sharp Transformers (Tokenization)
↓
Sentence Similarity Model (ONNX)
↓
Unity Sentis (Inference)
↓
Cosine Similarity Scoring
↓
Threshold / Utility Logic
↓
NPC Finite State Machine (FSM)
---

## 🛠 Tech Stack

- Unity 2022.x LTS or later
- Unity Sentis (local neural network inference)
- Sharp Transformers (C# tokenizer for transformer models)
- ONNX sentence similarity model
- C# scripts for ML inference and NPC logic

---

## 📦 Complete Project Setup (Step-by-Step)

### 1️⃣ Clone the Repository

```bash
git clone <your-repo-url>
cd <your-project-folder>