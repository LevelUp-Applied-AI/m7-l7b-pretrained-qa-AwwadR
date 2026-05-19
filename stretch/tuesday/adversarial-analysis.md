# Adversarial QA Probe — Analysis Memo

## 1. Hypothesis

The targeted failure mode is **semantic distractor and span-boundary errors in medical-style QA**.

- **Input pattern:** The context contains multiple related medical or psychology concepts, such as symptoms, causes, diagnosis requirements, daily concerns, and treatment options. The question asks for one specific span, but the surrounding context includes nearby phrases that are semantically related.
- **Output pattern:** The model often selects a broad distractor phrase, an incomplete answer, or an over-extended span instead of the exact gold answer.
- **Why I hypothesize this:** The model is an extractive QA model, so it predicts a start and end span inside the context. When the context has many related concepts close together, the model may find the correct general region but choose imperfect span boundaries. This is especially likely in medical-style text because symptoms, causes, and treatments are often listed together in dense sentences.

## 2. Set Design

- Total examples: 35

- Tags used:
  - definition-distractor: 5 examples
  - symptom-distractor: 7 examples
  - everyday-concern-distractor: 6 examples
  - stress-anxiety-distractor: 3 examples
  - cause-diagnosis-distractor: 6 examples
  - cooccurring-treatment-distractor: 8 examples

- Why these tags:
  - **definition-distractor:** Tests whether the model can answer direct definition-style questions about GAD.
  - **symptom-distractor:** Tests whether the model can extract the correct symptom phrase when multiple symptoms appear near each other.
  - **everyday-concern-distractor:** Tests whether the model can identify a specific everyday concern instead of choosing a broad category phrase.
  - **stress-anxiety-distractor:** Tests whether the model can distinguish stress and anxiety definitions when both concepts are discussed together.
  - **cause-diagnosis-distractor:** Tests whether the model can extract exact causes, risk factors, and diagnosis requirements.
  - **cooccurring-treatment-distractor:** Tests whether the model can extract exact treatment or co-occurring condition phrases when several medical terms appear in the same context.

- Control examples: I did not use a separate `control` tag in this version. Instead, the `definition-distractor` group acts as the easiest comparison group because it contains direct definition questions with simple answer spans. This helps show that the model can perform well on straightforward questions, but struggles more when the question requires selecting a precise span from several related concepts.

## 3. Results

- Aggregate EM: 0.5143
- Aggregate F1: 0.7800
- Lab 7B baseline from `qa_metrics.json`: EM 0.3440; F1 0.4611

The adversarial GAD set performed higher than the broader Lab 7B baseline overall, with EM improving by +0.1703 and F1 improving by +0.3189. However, the per-pattern breakdown still surfaced targeted weaknesses. The model performed perfectly on direct definition questions, but struggled with categories that required selecting a precise answer span from several related concepts.

| Pattern | n | EM | F1 | vs. baseline |
|---|---:|---:|---:|---|
| definition-distractor | 5 | 1.0000 | 1.0000 | EM +0.6560 / F1 +0.5389 |
| symptom-distractor | 7 | 0.4286 | 0.7313 | EM +0.0846 / F1 +0.2702 |
| everyday-concern-distractor | 6 | 0.1667 | 0.4129 | EM -0.1773 / F1 -0.0482 |
| stress-anxiety-distractor | 3 | 0.6667 | 0.8519 | EM +0.3227 / F1 +0.3908 |
| cause-diagnosis-distractor | 6 | 0.6667 | 0.8687 | EM +0.3227 / F1 +0.4076 |
| cooccurring-treatment-distractor | 8 | 0.3750 | 0.8671 | EM +0.0310 / F1 +0.4060 |
| **Aggregate** | **35** | **0.5143** | **0.7800** | **EM +0.1703 / F1 +0.3189** |

The weakest category was `everyday-concern-distractor`, with EM = 0.1667 and F1 = 0.4129. This shows that the model struggled most when the question asked for a specific everyday concern, but the context also contained a broader phrase or multiple related concerns.

Specific failure examples:

- **GAD_13**  
  Question: "What work-related issue are adults with GAD often nervous about?"  
  Gold answer: "job security or performance"  
  Predicted answer: "everyday circumstances"  
  This is a clear semantic distractor error. The model selected a broad phrase instead of the specific work-related concern.

- **GAD_14**  
  Question: "What money-related issue are adults with GAD often nervous about?"  
  Gold answer: "finances"  
  Predicted answer: "everyday circumstances"  
  This shows that the model failed to identify the exact money-related concern when multiple everyday concerns appeared in the same sentence.

- **GAD_10**  
  Question: "What kind of pain may people with GAD experience?"  
  Gold answer: "headaches, muscle aches, stomachaches, or tension"  
  Predicted answer: "headaches"  
  This is a span-boundary error. The model found the correct symptom area but returned only one symptom instead of the full gold answer span.

- **GAD_24**  
  Question: "What external cause may increase the risk of developing GAD?"  
  Gold answer: "experiencing a traumatic event"  
  Predicted answer: "experiencing a traumatic event or being in a stressful environment"  
  This is an over-extended span error. The model selected the correct starting point but included extra information beyond the gold answer.

## 4. Production Defense

A concrete production defense would be **retraining or fine-tuning with adversarial medical-style QA examples** that include multiple related symptoms, concerns, causes, and treatments in the same context. This defense follows directly from the per-pattern results: the model performed perfectly on direct definition questions, but dropped sharply on dense categories like `everyday-concern-distractor`, `symptom-distractor`, and `cooccurring-treatment-distractor`.

Fine-tuning with examples like these would teach the model to choose more precise answer spans instead of broad distractor phrases or incomplete spans. I would also keep this adversarial GAD set as a regression test so future QA models are evaluated not only on general QA accuracy, but also on their ability to handle dense health-information contexts safely and precisely.