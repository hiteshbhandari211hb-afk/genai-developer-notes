# 01 - Foundations of AI, ML, Deep Learning & Generative AI

## 1. How Everything Fits Together (Hierarchy)

```mermaid
flowchart TB
    subgraph AI ["1. Artificial Intelligence (AI)"]
        direction TB
        AI_N["Broad branch of Computer Science<br/>Systems that reason, learn, and act autonomously"]
        subgraph ML ["2. Machine Learning (ML)"]
            direction TB
            ML_N["Subfield of AI<br/>Learns patterns from data without explicit rules"]
            subgraph DL ["3. Deep Learning (DL)"]
                direction TB
                DL_N["Subfield of ML<br/>Uses multi-layer Neural Networks for complex data"]
                subgraph GEN ["4. Generative AI (Gen AI)"]
                    direction TB
                    GEN_N["Subset of DL<br/>Creates new text, images, audio, code & synthetic data"]
                end
            end
        end
    end
    AI_N --> ML_N --> DL_N --> GEN_N
```

## 2. How the Workflow Differs

```mermaid
flowchart LR
    subgraph TRAD ["Traditional Programming"]
        direction TB
        T1["Data + Manual Rules"] --> T2["Program"] --> T3["Output"]
    end
    subgraph ML_FLOW ["Machine Learning"]
        direction TB
        M1["Data + Expected Output"] --> M2["Training"] --> M3["Model / Learned Rules"]
    end
    subgraph GEN_FLOW ["Generative AI"]
        direction TB
        G1["Prompt + Trained Model"] --> G2["Pattern-Based Generation"] --> G3["New Content"]
    end
```

---

## 3. Core Definitions & Examples

### Artificial Intelligence (AI)
- A **broad branch of Computer Science** (just like Physics is a branch of Science).
- Focuses on building **intelligent agents and systems** that can **reason, learn, and act autonomously**—similar to human thinking and decision-making.
- Does not strictly require learning from data; early AI systems relied on hand-crafted rules and logic.
- **Examples:**
  1. **Rule-based game/chess engines** — evaluate board states and choose optimal moves using programmed search logic.
  2. **Smart voice assistants** — interpret spoken commands to set alarms, answer queries, or control devices.

### Machine Learning (ML)
- A **subfield of AI** where a system **trains a model using input data** instead of following hard-coded `if-else` rules.
- Makes useful **predictions on new, never-before-seen data** drawn from the same type of data used during training.
- Gives computers the ability to **learn without explicit programming**.
- **Examples:**
  1. **Email spam filters** — learn from labelled spam and safe emails to flag new incoming messages.
  2. **Recommendation systems** — suggest movies, songs, or videos (e.g., Netflix, YouTube) based on user viewing patterns.

### Deep Learning (DL)
- A **subfield of Machine Learning** that uses **multi-layered artificial neural networks** (loosely inspired by how neurons connect in the human brain).
- Typically handles huge amounts of unstructured data (images, audio, video, raw text) and automatically extracts complex features across multiple layers—reducing the need for manual feature engineering.
- **Examples:**
  1. **Face Unlock / Facial recognition** — learns edges, shapes, and facial patterns across layers to verify identity.
  2. **Speech-to-text transcription** — converts raw spoken audio directly into written text in real time.

### Generative AI (Gen AI)
- A **subset of Deep Learning** (typically built on large neural architectures such as Transformers or Diffusion models) designed to **create brand-new content** from a user prompt.
- Can generate **text, imagery, audio, video, code, and synthetic data**.
- **Examples:**
  1. **AI text & coding assistants** — generate explanations, summaries, or Python/C++ code from natural-language prompts (e.g., Gemini, ChatGPT, GitHub Copilot).
  2. **AI image & audio generators** — produce illustrations, product visuals, or synthetic voiceovers from short text descriptions.

---

## 4. Quick Comparison Table

| Concept | Level | Core Goal | How It Learns / Works | Typical Output | Examples |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AI** | Broad field | Mimic human reasoning & action | Rules, logic, search, or learning | Decisions, actions | Chess bots, smart assistants |
| **ML** | Subfield of AI | Predict or classify from data | Learns statistical patterns from examples | Labels, scores, predictions | Spam filters, recommendations |
| **Deep Learning** | Subfield of ML | Understand complex raw data | Multi-layer artificial neural networks | Recognition, translations, detections | Face Unlock, speech-to-text |
| **Generative AI** | Subset of DL | Create brand-new content | Large neural networks predicting patterns step by step | Text, images, audio, video, code, synthetic data | AI chat/code tools, image generators |

---

## 5. Key Concepts to Remember

- **Generative AI is NOT a database:** Training data is generally not stored inside the model to copy-paste later. The model learns patterns and stores them as mathematical **weights/parameters**. *(To connect a model to fresh external data or a database at query time, engineers use **RAG — Retrieval-Augmented Generation**.)*
- **Same-distribution rule:** A trained ML model typically performs well only on unseen data similar to what it was trained on (e.g., a spam-trained model will not predict weather).
- **Explicit rules vs. learned patterns:** Traditional coding tells the computer *how* to solve a problem step by step. ML shows the computer *data and examples* so it learns the rules on its own.

---

## 6. Essential Glossary

- **Model:** The trained mathematical file/program that captures patterns learned from data.
- **Training:** The process of feeding data to an algorithm so it adjusts its internal parameters to reduce errors.
- **Inference:** Using an already-trained model to make a prediction or generate output for new input.
- **Parameters / Weights:** Internal numerical values inside a model that store what it learned during training.
- **Prompt:** The input instruction, question, or context you give to a Generative AI model.
- **Neural Network:** Connected layers of mathematical nodes that detect increasingly complex patterns in data.
- **Synthetic Data:** AI-generated artificial data that resembles real-world data (useful when real data is scarce or private).

---

## 7. Quick Self-Check

<details>
<summary><b>Q1. Can a system be AI without using Machine Learning?</b></summary>
Yes. Traditional rule-based programs (like classic chess bots using fixed logic and search trees) fall under AI without learning from data.
</details>

<details>
<summary><b>Q2. What is the main difference between traditional ML and Generative AI?</b></summary>
Traditional ML typically predicts or classifies existing data (e.g., spam vs. not spam). Generative AI creates brand-new content (e.g., text, images, code, synthetic data) from learned patterns.
</details>

<details>
<summary><b>Q3. Why does Generative AI not work like a search engine or database?</b></summary>
Instead of looking up stored records word for word, it uses mathematical weights learned during training to generate new responses step by step.
</details>
