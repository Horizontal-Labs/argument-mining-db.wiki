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


| Metric           | Argument Type | Stance     |
|------------------|----------------|------------|
| Accuracy         | 0.8848         | 0.5135     |
| Precision        | 0.9005         | 0.5141     |
| Recall           | 0.8848         | 0.5135     |
| F1 Score         | 0.8837         | 0.5061     |
| Test Runtime     | 94.79 s        | —          |
---

## 2. Mistral-7B-Instruct (Fine-Tuning)

**Training Summary:**
- `global_step`: 375
- `epoch`: 3.0
- `training_loss`: 0.94021
  - `loss_type`: 0.01941
  - `loss_stance`: 0.8301

**Evaluation Metrics:**
- `test_loss`: 0.8612
- `test_runtime`: 101.54

### Classification Performance:

| Metric           | Argument Type | Stance     |
|------------------|----------------|------------|
| Accuracy         | 0.8462         | 0.4625     |
| Precision        | 0.8627         | 0.4718     |
| Recall           | 0.8462         | 0.4625     |
| F1 Score         | 0.8439         | 0.4553     |
| Test Runtime     | 102.47 s       | —          |

---

## Observations

- **DeBERTa** achieved stronger performance overall, particularly in stance classification, benefiting from task-specific fine-tuning.
- **Mistral-7B** Argument classification accuracy with Mistral was notably strong, even without task-specific fine-tuning.

---

## Conclusion

I evaluated two models for stance classification and argument type detection: Microsoft’s DeBERTa and Mistral-7B-Instruct. DeBERTa, fine-tuned specifically for the task, achieved higher overall accuracy, particularly in stance detection. Mistral-7B-Instruct was evaluated using the same notebook and setup, and demonstrated strong performance in argument type detection along with competitive results in classification.