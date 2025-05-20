# Overview
We experiment with fine-tuning pretrained models (BERT, DeepSeek) and explore in-context/few-shot learning to balance performance, computational costs, and generalization.

The decision on which approach will be used is going to depend on several factors and limitations taking empirical and practical factors into account. The evaluation will be guided by:
- Quantitative evaluation of classic NLP metrics like Precision, Recall, F1-Score on benchmark datasets
- Consideration of training and inference efficiency and hosting possibility based on available hardware ressources
- Interference Latency (model responsiveness and suitability for a real-time application)
- Compatibility with modular software architectures suitable for deployment and integration with visualisation frameworks

## **Core Approaches**
We explore different strategies to adapt language models for argument mining:

### **1. Fine-Tuning Pretrained Models**
Objective: Adapt general-purpose models to specialize in argumentative tasks (e.g., claim detection, stance classification).

**Models:**

**BERT:** A bidirectional transformer model excelling at understanding context in both directions. Fine-tuned on labeled debate data, it learns to map argument components (claims, premises) to their roles.

**DeepSeek:** A compact transformer model designed for efficiency. Its smaller size allows faster training while retaining competitive performance on tasks like premise extraction.

**Hybrid Architectures:** Combining BERT with lightweight decoders (e.g., LSTM layers) to balance accuracy and computational cost.

### Key Concepts:

**Transfer Learning:** Leveraging knowledge from pretraining (e.g., general language understanding) to improve argument mining with limited labeled data.

**Domain Adaptation:** Adjusting models to handle domain-specific language (e.g., political debates vs. legal texts).

## **2. In-Context Learning**
**Objective:** Guide models to perform tasks using examples embedded in prompts, avoiding explicit fine-tuning.

**Use Cases:**

Rapid prototyping for new domains (e.g., medical debates) with no labeled data.

Generating argument summaries or detecting implicit claims.

**Models:**

**GPT-4/3.5:** Generative models that infer patterns from contextual examples. For instance, providing a template like:

Text: "[Input]"  
Claim: [Expected Output]  
Premise: [Expected Output]  
Open-Source Alternatives: Models like LLaMA or Mistral-7B, optimized for instruction-following.

**Strengths:**

Flexibility: Adapts to new tasks without retraining.

Reduced Annotation Effort: Requires only a few high-quality examples.

**Limitations:**

Output consistency depends on prompt design.

Struggles with complex argument structures (e.g., nested premises).

### 3. **Few-Shot Learning**
**Objective:** Train models with minimal labeled examples (e.g., 5–20 per class).

**Methods:**

Metric-Based Learning: Compare input text to a small set of labeled examples using similarity metrics (e.g., cosine similarity).

Prompt Tuning: Soft-prompts (learnable vectors) guide models to focus on argumentative features.

Advantages:

Balances flexibility (like in-context learning) and stability (like fine-tuning).

Effective for niche domains (e.g., climate policy debates).


## Future Directions
### Multimodal Integration:

Combining text with audio/video cues (e.g., tone, gestures) to improve claim detection in debates.

### Symbolic-AI Hybrids:

Merging neural networks with rule-based systems (e.g., logic-based argument graphs) for structured reasoning.