# Arabic Punctuation Restoration — Multi-Backbone Ensemble

An Arabic punctuation restoration system developed for the **Muraqqam Challenge**, hosted by Dal in collaboration with the King Salman Global Academy for Arabic Language.

The solution predicts seven punctuation marks:

`.` `،` `؟` `!` `:` `؛` `-`

It combines two Arabic transformer backbones—**MARBERTv2** and **AraBERTv02**—and applies word-level probability ensembling, adaptive oversampling, threshold calibration, and lightweight linguistic priors.

## Competition Results

| Leaderboard | Macro-F1 |
| --- | ---: |
| Private | **0.679** |
| Public | **0.660** |

## Key Components

- **Multi-backbone ensemble:** combines MARBERTv2 and AraBERTv02 to benefit from their complementary language coverage.
- **Long-context processing:** uses overlapping chunks of approximately 100 words and up to 384 subword tokens.
- **Adaptive oversampling:** gives greater representation to rare punctuation marks such as `؟`, `!`, `؛`, `:`, and `-`.
- **Asymmetric loss:** improves learning under severe label imbalance.
- **Independent tokenization:** each backbone uses its own tokenizer before word-level probabilities are averaged.
- **Threshold calibration:** tunes decision thresholds on the validation split.
- **Constrained decoding:** restricts predictions to punctuation patterns observed in the training data.
- **Linguistic priors:** adds lightweight Arabic-specific hints for question marks and colons.

## Repository Structure

```text
.
├── arabic_punctuation_restoration.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

Competition data, trained checkpoints, and submission files are intentionally not included.

## Requirements

- Python 3.10+
- A CUDA-capable GPU is strongly recommended
- Kaggle T4/T4 x2 or a comparable Colab GPU

Install the dependencies with:

```bash
pip install -r requirements.txt
```

## Data

Download the competition files from the official Muraqqam Challenge page and make the following files available to the notebook:

```text
train.csv
test.csv
sample_submission.csv
```

The notebook automatically searches for these files under `/kaggle/input`, the current working directory, or `/content`.

> The competition dataset is not redistributed in this repository. Please obtain and use it according to the competition rules.

## Usage

1. Open `arabic_punctuation_restoration.ipynb` in Kaggle or Google Colab.
2. Attach or upload the competition dataset.
3. Select a supported GPU accelerator.
4. Run all cells in order.
5. The notebook trains both backbones, calibrates the ensemble, validates the output format, and writes `submission.csv`.

Training two transformer backbones can take considerable time and GPU memory. The notebook was designed for Kaggle/Colab GPU environments and uses only the competition data for supervised training.

## Models

- `UBC-NLP/MARBERTv2`
- `aubmindlab/bert-base-arabertv02`

The pretrained models are downloaded from Hugging Face at runtime. Their weights are not stored in this repository and remain subject to their respective licenses and terms.

## Reproducibility

The default random seed is `42`. Results may vary slightly depending on the GPU, library versions, and runtime environment.

## Contributors

Developed collaboratively for the Muraqqam Challenge.

- Joory Ali Aldossary
- Muhannad Aldossary

## Acknowledgements

This project was created as a submission to the Muraqqam Challenge. Thanks to the challenge organizers and the King Salman Global Academy for Arabic Language for supporting Arabic NLP research and development.

## Disclaimer

This repository presents an experimental competition solution. It is not an official implementation from the competition organizers and is not intended as a production-ready punctuation service.
