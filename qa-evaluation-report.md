# QA Evaluation Report

## Dataset description

This evaluation uses a curated tech/entertainment news QA dataset with 1,000 examples. Each example contains a question, a context passage, and a gold extractive answer span.

## Model

I evaluated `distilbert-base-cased-distilled-squad`, a pre-trained extractive question-answering model from Hugging Face.

Hugging Face model: https://huggingface.co/distilbert-base-cased-distilled-squad

## Aggregate metrics

The model achieved an Exact Match (EM) score of **0.34** and a token-F1 score of **0.46** across **1,000** examples.

The token-F1 score is higher than EM, which suggests that the model often found answers that partially overlapped with the gold answer but did not exactly match the full gold span. This pattern usually means the model sometimes finds the right area of the context, but makes boundary mistakes, predicts incomplete spans, or selects related but incorrect text.

## Failure-mode taxonomy

### 1. Model picks a distractor entity

- qid: `NEWS_0397_Q1`
- Question: Who believes Colton Harris-Moore may be stealing, crash-landing small planes?
- Gold answer: `Police`
- Predicted answer: `Wallace`

The model selected a person/entity mentioned in the context instead of the correct group that answers the question. This suggests the model can be distracted by nearby named entities when the passage includes multiple possible people or organizations.

### 2. Wrong numeric answer

- qid: `NEWS_0408_Q2`
- Question: How many Academy Awards was "Slumdog Millionaire" nominated for?
- Gold answer: `10`
- Predicted answer: `three`

The model chose the wrong number from the context. This is risky because numeric QA often needs exactness, and a small-looking mistake can completely change the meaning of the answer.

### 3. Wrong answer type / semantic mismatch

- qid: `NEWS_0836_Q3`
- Question: What is Sicko?
- Gold answer: `documentary`
- Predicted answer: `who we put in power`

The question asks for the type/category of "Sicko," but the model returned an unrelated phrase. This shows a semantic mismatch where the model did not correctly identify what kind of answer the question required.

## Domain judgment

I would not ship this model directly for production QA in a sensitive domain such as legal contracts. Even though the model can sometimes find partially correct answers, the EM score of **0.34** and token-F1 score of **0.46** show that many predictions are incomplete or incorrect. For legal QA, faithfulness, calibration, and no-answer support would be necessary before deployment.