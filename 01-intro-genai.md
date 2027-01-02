# 01 - Introduction to Generative AI

## Learning Path
- [ ] **(i) Beginner:** Introduction to Generative AI
- [ ] **(ii) Advanced:** Generative AI for Developers

## Course Objectives (4 Core Topics)
1. Define Generative AI
2. Explain how Generative AI works
3. Describe Generative AI model types
4. Describe Generative AI applications

## Hierarchy: AI → ML → Deep Learning → Generative AI

```mermaid
flowchart TB
    subgraph AI["Artificial Intelligence (AI) — Broad Field"]
        A1["Reason, learn & act autonomously"]
        subgraph ML["Machine Learning (ML) — Subfield of AI"]
            M1["Learns from data without explicit coding"]
            subgraph DL["Deep Learning (DL) — Subfield of ML"]
                D1["Multi-layer Neural Networks"]
                GEN["Generative AI — Creates new content<br/>(Text, Images, Audio, Code, Synthetic Data)"]
            end
        end
    end
```

## Key Definitions

### Artificial Intelligence (AI)
- A **branch of Computer Science** (like Physics is a branch of Science).
- Builds **intelligent systems/agents** that can **reason, learn, and act autonomously** like humans.
- **Examples:** Rule-based chess bots, smart voice assistants.

### Machine Learning (ML)
- A **subfield of AI** that **trains a model from input data**.
- Makes predictions on **new, unseen data** similar to its training data.
- Gives computers the ability to **learn without explicit programming** (no hard-coded `if-else` rules).
- **Examples:** Email spam filters, YouTube/Netflix recommendations.

### Deep Learning (DL)
- A **subfield of ML** that uses **multi-layer artificial neural networks**.
- Automatically learns complex patterns from large raw data (images, audio, text).
- **Examples:** Face Unlock, speech-to-text transcription.

### Generative AI (Gen AI)
- A **subset of Deep Learning** that **creates new content** such as **text, imagery, audio, code, and synthetic data**.
- **Examples:** Gemini / ChatGPT (text & code), image generators (e.g., DALL-E).

## Core Concepts
- **Not a database:** It generally learns patterns as mathematical **weights/parameters** instead of copying stored records word for word.
- **Synthetic data:** AI-generated artificial data that resembles real-world data (useful when real data is private or limited).
