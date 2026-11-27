---
title: Evaluation Metric Reference
module: References and Resources
category: Research Papers
resource_type: reference
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - evaluation-metrics
  - machine-learning
  - research-method
  - template
url: https://scikit-learn.org/stable/modules/model_evaluation.html
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 10-Malware-Analysis
---

# Evaluation Metric Reference

> [!info]+ Key idea
>
> This reference explains common evaluation measures and when they mislead. It helps a reader choose a metric that matches the security question instead of copying whatever a paper reported.

> [!warning+] Accuracy is not enough
>
> In security tasks, the harmful class is usually rare. A classifier that labels everything as benign can have high accuracy and no security value. Always ask what the false negatives cost.

---

## 1. Purpose

A metric is a number that summarizes performance. The choice of metric is a research decision. Different metrics reward different behavior. A paper that reports only one metric may hide a weakness.

This reference gives short definitions, formulas where useful, and guidance for security work. It is not a complete statistics text. It is written for a learner who needs to read a paper's evaluation section and ask the right questions.

Use it with `[[Methodology-Comparison]]` and `[[Dataset-Catalog]]`. Those notes cover design and data. This note covers the measure applied to the result.

---

## 2. Confusion Matrix

The confusion matrix is the base for many metrics. It counts four outcomes.

- True positive, shortened to TP: a harmful case correctly identified as harmful.
- False positive, shortened to FP: a benign case incorrectly identified as harmful.
- True negative, shortened to TN: a benign case correctly identified as benign.
- False negative, shortened to FN: a harmful case incorrectly identified as benign.

In a security detector, a false negative means an attack was missed. A false positive means an analyst must investigate a harmless event. The two errors have different costs. A metric that treats them as equal is a poor summary for a real deployment.

|  | Predicted harmful | Predicted benign |
|---|---|---|
| Actually harmful | TP | FN |
| Actually benign | FP | TN |

---

## 3. Basic Metrics

### Accuracy

Accuracy is the fraction of correct predictions.

`accuracy = (TP + TN) / (TP + TN + FP + FN)`

Accuracy is easy to understand and easy to misuse. When harmful cases are rare, a model can score high by predicting benign for everything. Always report the class balance alongside accuracy.

### Precision

Precision is the fraction of predicted harmful cases that are truly harmful.

`precision = TP / (TP + FP)`

Precision answers a question about analyst workload. Low precision means many alerts are false. In a security operations center, low precision creates alert fatigue.

### Recall

Recall is also called sensitivity or true positive rate. It is the fraction of truly harmful cases that were found.

`recall = TP / (TP + FN)`

Recall answers a question about missed attacks. Low recall means the detector misses harmful cases. In a high-impact setting, recall is often more important than precision.

### Specificity

Specificity is also called the true negative rate. It is the fraction of truly benign cases correctly identified.

`specificity = TN / (TN + FP)`

Specificity matters when false positives have a high cost, such as blocking legitimate users.

### F1 score

The F1 score is the harmonic mean of precision and recall.

`F1 = 2 * precision * recall / (precision + recall)`

The harmonic mean punishes an imbalance between precision and recall. A model with high precision and near-zero recall gets a low F1 score. This makes F1 more informative than accuracy on imbalanced tasks. F1 still treats the two errors as equally important, which may not match a security context.

---

## 4. Threshold-Dependent Metrics

Many detectors output a score, not a label. A threshold turns the score into a decision. Changing the threshold trades precision against recall.

### Receiver operating characteristic

A receiver operating characteristic curve, shortened to ROC curve, plots true positive rate against false positive rate as the threshold changes. The area under the curve is shortened to ROC AUC. A value near one is better. A value near 0.5 is close to random ranking.

ROC AUC has a weakness on highly imbalanced data. Because the horizontal axis is the false positive rate, a large number of benign cases can hide a large absolute number of false positives. A curve can look good while the system produces many useless alerts.

### Precision-recall curve

A precision-recall curve plots precision against recall at different thresholds. The area under that curve is shortened to PR AUC. Precision-recall curves are often more informative when the positive class is rare.

### Choosing between them

Use ROC AUC when the classes are balanced and the cost of false positives is moderate. Use precision-recall curves when harmful cases are rare or when false positives dominate operational cost. State the choice and the reason in a report.

---

## 5. Metrics for Ranking

Some systems return a ranked list. A security analyst may only inspect the top results.

- Precision at k measures precision among the top k results.
- Mean average precision summarizes precision across several relevant items.
- Normalized discounted cumulative gain, shortened to NDCG, rewards putting highly relevant items near the top.

These measures fit tasks such as ranking alerts for review. They do not fit a detector that must decide on every input.

---

## 6. Metrics for Security and Privacy

### Detection rate and false alarm rate

Detection rate is another name for recall in an intrusion detection context. False alarm rate is another name for false positive rate. Security papers often use these terms. Record which definition is used, because some authors define false alarm rate per hour rather than per benign event.

### False discovery rate

False discovery rate is the fraction of alerts that are false.

`false discovery rate = FP / (TP + FP)`

This is one minus precision. It speaks directly to analyst workload.

### Privacy parameters

Differential privacy uses epsilon and delta to describe a guarantee. These are not performance metrics in the accuracy sense. They are parameters of a privacy claim. A model with strong privacy and low accuracy may still be the right choice. A model with high accuracy and no privacy guarantee answers a different question. See `[[Paper-Privacy-Preserving-ML]]`.

### Robustness measures

In adversarial work, a common measure is performance under attack rather than performance on clean data. A useful report includes both. A model that is accurate on clean data and collapses under small changes is weak. See `[[Paper-Malware-Detection-ML]]`.

---

## 7. Choosing a Metric

Use the following questions in order.

1. What decision will the system support?
2. What is the cost of a false negative?
3. What is the cost of a false positive?
4. Is the harmful class rare?
5. Does the system output a label or a score?
6. Will a human review the top results or every result?
7. Does the task involve a formal privacy or robustness claim?

Write the answers before selecting a metric. A metric chosen after seeing the results invites bias.

> [!note]+ Own guidance
>
> The selection questions are written by the vault author. They are general research guidance. The official scikit-learn documentation linked at the end gives implementation details for the common metrics.

---

## 8. Reporting Rules

A good evaluation section reports the following.

- Class balance in the dataset.
- The metric definition, especially when names vary.
- The threshold, if a threshold was used.
- Both false positive and false negative behavior.
- A baseline for comparison.
- Uncertainty, such as a confidence interval or results across several runs.
- Dataset version and split.

A bad evaluation reports a single number with no baseline. A reader should not treat such a number as evidence.

---

## 9. Common Mistakes

### Mistake one: accuracy on imbalanced data

This is the most common error. A detector with 99 percent accuracy may still miss every attack if attacks are one percent of the data. Always inspect the confusion matrix.

### Mistake two: data leakage

Near-duplicate samples in training and test sets inflate results. This matters in malware work, where samples from the same family may be similar. Record how splits were made.

### Mistake three: comparing different metrics

A recall of 0.9 is not comparable to an ROC AUC of 0.9. They measure different things. Do not place them in the same column without a note.

### Mistake four: ignoring thresholds

A reported score may depend on a chosen threshold. If the threshold is not stated, the result cannot be repeated.

### Mistake five: treating a proxy as the goal

A metric is a proxy for a real outcome. High detection rate is not the same as fewer breaches. State what the metric does not capture.

---

## 10. Relation to Vault Notes

- `[[Paper-Comparison-Matrix]]` has a metrics column that this reference helps interpret.
- `[[Methodology-Comparison]]` records dependent variables, which are the things the metrics measure.
- `[[Dataset-Catalog]]` records class balance and labeling, which determine whether a metric is meaningful.
- `[[Paper-CVSS-Metrics]]` discusses a scoring system that is a measurement of severity, not a model performance metric. Keep the two ideas separate.

The folder `10-Malware-Analysis/` is referenced by path because it belongs to another module.

---

## 11. Quick Reference Table

| Question | Suitable measure |
|---|---|
| How many predictions were correct overall | Accuracy, with class balance noted |
| How many alerts are false | Precision or false discovery rate |
| How many attacks were missed | Recall or detection rate |
| Need a single balance of precision and recall | F1 score |
| Need a threshold-independent view with balanced classes | ROC AUC |
| Need a threshold-independent view with rare positives | PR AUC |
| Need to rank a short list for review | Precision at k or NDCG |
| Need to state a formal privacy guarantee | Epsilon and delta |
| Need to measure robustness | Performance under defined attacks |

---

## Worked Interpretation Exercise

A detector is tested on a set of 10,000 events. The security team reports that 50 events are harmful and 9,950 are benign. A system labels every event as benign. It would be correct on 9,950 events.

`accuracy = 9950 / 10000 = 0.995`

This looks excellent. The confusion matrix tells a different story. True positives are zero. False negatives are 50. Recall is zero. The system missed every harmful event. This is the classic base-rate problem.

> [!note]+ Illustrative only
>
> The numbers in this exercise are synthetic. They are not taken from any paper in this folder.

Now suppose a second system finds 40 harmful events, raises 30 false alarms, and misses 10 harmful events. Precision and recall are as follows.

`precision = 40 / (40 + 30) = 0.571`

`recall = 40 / (40 + 10) = 0.8`

`F1 = 2 * 0.571 * 0.8 / (0.571 + 0.8) = 0.666`

The second system is far more useful than the first, even though its accuracy is lower. The exercise shows why a security report should never stop at accuracy. It should show the confusion matrix and explain the cost of each error type.

### How to apply the exercise to a paper

When a paper reports a metric, reconstruct the confusion matrix if possible. If the paper does not provide enough data, say so. Ask whether the class balance is stated. Ask whether the threshold is stated. Ask whether the baseline makes sense. These questions turn a number into evidence.

---

## Maintenance Notes

Metric guidance changes as libraries and practices change. Recheck the official documentation linked at the end when a note is revised. Keep the definitions stable across the vault. If a paper uses a name differently, record the paper's definition rather than forcing it into this reference.

Notes in this domain are linked with `[[Note Name]]`. The folder `10-Malware-Analysis/` is referenced by path because it belongs to another module.

---

## References

- [scikit-learn model evaluation documentation](https://scikit-learn.org/stable/modules/model_evaluation.html) — scikit-learn. Accessed 2026-11-27.
- [PRISMA statement](https://www.prisma-statement.org/) — PRISMA. Accessed 2026-11-27.
- [Crossref REST API documentation](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) — Crossref. Accessed 2026-11-27.
