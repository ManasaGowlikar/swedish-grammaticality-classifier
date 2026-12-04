
# Swedish Grammaticality Classifier

A machine learning system for scoring the grammatical correctness
of Swedish sentences on a continuous scale from 0 to 1.

## Model

The system uses:
- AI-Sweden-Models/ModernBERT-large as the text encoder
- Attention-mask mean pooling for sentence representations
- StandardScaler for feature normalization
- Support Vector Regression (SVR) for grammaticality scoring

## Dataset

The training dataset contains 478 labelled examples.

Dataset: https://huggingface.co/datasets/Manasa31/swedish-grammaticality-data

Examples belonging to the same group should remain in the same split
to avoid data leakage.

## Model repository

https://huggingface.co/Manasa31/swedish-grammaticality-scorer

## Evaluation

Held-out test results:

| Metric | Result |
|---|---:|
| Spearman correlation | 0.528 |
| ROC-AUC | 0.783 |
| Evaluation time | 32.3 seconds |
| Throughput | 223 samples/min |

Evaluation was conducted on CPU. Runtime depends on hardware.

## Installation

Install dependencies:

    pip install -r requirements.txt

## Training

Place the training file at `data/train.jsonl`, then run:

    python train.py

## Prediction

Place the input JSONL file at `input.jsonl` and the trained
regressor at `svr.joblib`, then run:

    python predict.py --input input.jsonl --output predictions.jsonl

Input format:

    {"id": 1, "text": "Jag tycker om att läsa."}

Output format:

    {"id": 1, "score": 0.92}

Scores are clipped to the range [0, 1].

## Limitations

The dataset is relatively small. The model may not generalize
to all types of Swedish grammatical errors, domains or text styles.
The scores should be interpreted as model estimates rather than
definitive linguistic judgments.

## Author

Manasa Gowlikar
