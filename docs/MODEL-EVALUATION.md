# Model Evaluation Checklist

## Before training
- Define the engineering question and target label.
- Establish a simple, interpretable baseline.
- Confirm that features do not leak the target or future information.
- Choose a split strategy suitable for time-series and device data.

## Report
- Dataset version and provenance.
- Number of records and class distribution.
- Split strategy and random seeds where applicable.
- Precision, recall, F1 and confusion matrix for classification.
- False alarm and missed-event rates where operationally relevant.
- Model size, RAM use, flash use and inference latency on target.
- Power measurement method and conditions, if measured.
- Known limitations and out-of-distribution behaviour.

Accuracy alone is not sufficient for an industrial fault-detection claim.
