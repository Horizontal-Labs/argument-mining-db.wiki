Definitions of technical terms, concepts, and datasets used in this project.

## Argument Mining Concepts
**Argument Discourse Unit (ADU)**: The smallest meaningful component of an argument (e.g., a claim or premise).

**Claim:** A statement asserting a position (e.g., "Taxes should be lowered").

**Premise:** A supporting statement that provides evidence for a claim (e.g., "High taxes discourage innovation").

**Stance:** The position of an argument (pro/con) relative to a topic.

**Support/Attack Relationships:** How premises either back up (support) or oppose (attack) claims.

## Models & Techniques
**BERT:** A transformer-based model that reads text bidirectionally (left-to-right and right-to-left) to understand context.

**GPT:** A generative transformer model that predicts text sequentially (left-to-right) for tasks like text generation.

**LSTMs:** A type of recurrent neural network (RNN) that processes sequences (e.g., text) with memory cells.

**Transformer:** A neural network architecture using self-attention to process entire text sequences in parallel. Orginally designed as an encoder-decoder architecture (e.g. BART) for machine translation. Variants use encoders only (e.g. BERT) or decoders only (e.g. GPT). 

**Attention Mechanism:** A method for models to focus on specific parts of input text when making predictions.

**Tokenization:** Splitting text into smaller units (tokens) like words or subwords (e.g., "unbelievable" → ["un", "believ", "able"]).

**Embeddings:** Numerical representations of words/tokens that capture their meaning (e.g., similar words have similar vectors).

**Fine-tuning:** Adapting a pre-trained model (e.g., BERT) to a specific task (e.g., claim detection).

**Pre-training:** Training a model on a large general dataset (e.g., Wikipedia) before fine-tuning.

**In-context Learning:** Guiding decoder-only models (e.g., GPT) using prompts with examples instead of explicit training (fine-tuning).

**Instruction Learning:** Training approach where a decoder-only language model is fine-tuned or trained to follow explicit instructions provided in the input prompt

**Multitask Approach:** A fine-tuning strategy where a language model is trained simultaneously on multiple different tasks.

**Classification Header:** A task-specific output layer added on top of an encoder-only model (like BERT) designed for classification tasks. Typically consists of a simple neural network layer (e.g., a linear layer) that takes the encoder’s output and maps it to class probabilities. 

**Prompt Engineering:** Designing input prompts to improve model outputs (e.g., clarifying "claim" vs. "premise").

## Evaluation & Metrics
**Precision:** The percentage of correctly identified argument components (e.g., claims) out of all detected components.

**Recall:** The percentage of actual argument components successfully detected by the model.

**F1-Score:** A balanced average of precision and recall.

**Accuracy:** The overall correctness of model predictions.

**Domain Adaptation:** Adjusting models to perform well on data from new domains (e.g., politics → law).

**Datasets**
**args.me Corpus:** A large collection of structured debates with labeled claims and premises.

**IBM Datasets:** Argument mining datasets from IBM’s Project Debater, focusing on evidence detection and stance classification.



## Technical Terms


**Encoder/Decoder:**

**Encoder:** Processes input text into contextual representations / embeddings.

**Decoder:** Generates output (e.g., summaries) based on input or context (e.g. encoded vectors)

**Decoder-Only Transformers**: Models that use only the decoder part of the transformer architecture to both understand and generate text.

**Multi-head Attention:** Using multiple attention mechanisms in parallel to capture different types of relationships.

**Grokking:** A phenomenon where model performance suddenly improves after extended training, even after initial stagnation.

## Challenges & Ethics
**Bias:** Unfair model behavior due to skewed training data (e.g., favoring majority viewpoints).

**Overfitting:** When a model memorizes training data but fails to generalize to new examples.

**Noisy Text:** Unstructured or informal language (e.g., social media posts) that complicates argument detection.

## Miscellaneous
**Hybrid Approaches:** Combining rule-based systems (e.g., logic rules) with machine learning models.

**Rule-based NLP:** Systems relying on handcrafted rules (e.g., "if sentence contains 'therefore', label as claim").