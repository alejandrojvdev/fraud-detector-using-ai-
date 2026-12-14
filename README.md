# Credit card fraud detection

**Project scaffold** · The training code, prediction API and dashboard are placeholders. There is no trained model or public scoring service yet.

## The question

If a review team can check only a small fraction of transactions, which transactions should it review first?

## Planned evaluation

1. Generate synthetic transactions with timestamps, anonymised account identifiers and known labels.
2. Reserve the latest period for testing. Compute each feature using only information available when the transaction occurred.
3. Compare a simple baseline with a classifier at the same daily review capacity.
4. Report precision, recall and false alerts per 1,000 transactions. Show how the results change when review capacity changes.

## First milestone

A repeatable offline experiment that takes a sample file and produces a ranked review queue, a confusion matrix and a short evaluation report. The API and dashboard come after the scoring workflow is tested.
