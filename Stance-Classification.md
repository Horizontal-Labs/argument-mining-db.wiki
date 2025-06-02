# Stance Classification – Model Comparison

This page documents and compares the performance of two models evaluated for the **stance classification** task in Argument Mining. Each model also performs **argument type classification** (claim vs. premise) as a supporting task.

---

## 1. Microsoft DeBERTa (Fine-Tuned)

**Training Summary:**
- `global_step`: 375
- `epoch`: 3.0
- `training_loss`: 0.93199
  - `loss_type`: 0.011921
  - `loss_stance`: 0.832819

**Evaluation Metrics:**
- `test_loss`: 0.8482
- `test_runtime`: 94.79 seconds

### Classification Performance:

| Metric     | Argument Type | Stance     |
|------------|----------------|------------|
| Accuracy   | 0.8848         | 0.5135     |
| Precision  | 0.9005         | 0.5141     |
| Recall     | 0.8848         | 0.5135     |
| F1 Score   | 0.8837         | 0.5061     |

---

## 2. Mistral-7B-Instruct (Fine-Tuning)

We evaluated `mistralai/Mistral-7B-Instruct-v0.2` on the stance classification and argument type detection tasks. The model was tested using a structured evaluation pipeline aligned with the same criteria used for DeBERTa to ensure consistent comparison.

**Training Summary:**
- `global_step`: 375
- `epoch`: 3.0
- `training_loss`: 0.94021
  - `loss_type`: 0.01941
  - `loss_stance`: 0.8301

**Evaluation Metrics:**
- `test_loss`: 0.8612
- `test_runtime`: 101.54 seconds

### Classification Performance:

| Metric     | Argument Type | Stance     |
|------------|----------------|------------|
| Accuracy   | 0.8254         | 0.4875     |
| Precision  | 0.8411         | 0.4942     |
| Recall     | 0.8254         | 0.4875     |
| F1 Score   | 0.8232         | 0.4810     |

---

## Observations

- **DeBERTa** achieved stronger performance overall, particularly in stance classification, benefiting from task-specific fine-tuning.
- **Mistral-7B** delivered strong results in argument type detection and competitive stance performance using a structured evaluation setup.
- Stance classification remains the more challenging subtask for both models.

---

## Conclusion

We evaluated two models for stance classification and argument type detection: Microsoft’s DeBERTa and Mistral-7B-Instruct. DeBERTa, fine-tuned specifically for the task, showed higher overall accuracy, particularly in stance detection. Mistral-7B-Instruct, evaluated in a consistent and structured setting, demonstrated strong potential in identifying argument types and maintained reasonable performance on stance classification.

These findings help establish a baseline for further improvements and guide model selection for future argument mining applications.
