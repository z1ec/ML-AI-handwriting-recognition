# Handwriting Recognition with Neural Networks

My first machine learning project: a program that looks at a handwritten character and says what it is. It starts with digits, moves on to letters, and ends with almost every character on a keyboard.

> **Status:** in progress, December 2026 – January 2027. Stage 1 of 6 is done.

```mermaid
flowchart LR
    A["Handwritten<br/>character"] --> B["28 × 28 pixels<br/>= 784 numbers"]
    B --> C["Neural network"]
    C --> D["Probability<br/>for each character"]
    D --> E["Answer: 7"]
```

![25 handwritten digits from the dataset, with their labels](docs/images/samples.png)

## Why this project

Recognizing characters is a small problem with a long history in industry: in the 1990s, networks like these were reading bank checks. It is a good place to see how training really works, from the first line of NumPy to a working demo.

I build each model myself and compare it with the previous one, so every step has a number to beat.

## Stages

| # | Stage | Characters | Model | Test accuracy |
| --- | --- | --- | --- | --- |
| 1 | First look | digits | compare with the average digit | 81.5% |
| 2 | First training | digits | one layer, NumPy | – |
| 3 | Neural network | digits | two layers, PyTorch | – |
| 4 | Letters | digits and letters, 47 classes | convolutional network | – |
| 5 | Keyboard | ASCII, 93 classes | transfer learning | – |
| 6 | Demo | drawn by you | best model in the browser | – |

## Data

| Dataset | What is inside | Used in |
| --- | --- | --- |
| [EMNIST Digits](https://www.nist.gov/itl/products-and-services/emnist-dataset) | 280,000 digits, 10 classes | stages 1–3 |
| [EMNIST Balanced](https://www.nist.gov/itl/products-and-services/emnist-dataset) | 131,600 digits and letters, 47 classes | stage 4 |
| [Handwritten characters database](https://github.com/sueiras/handwritting_characters_database) | 62,382 ASCII characters, 93 classes | stage 5 |

The datasets are downloaded locally and are not stored in this repository.

## Project structure

```text
src/         models, training, evaluation
notebooks/   data exploration and experiments
docs/        roadmap, tasks, learning log
data/        local only, never committed
```

## Docs

- [Roadmap](docs/roadmap.md)
- [Learning log](docs/log.md)

## What comes next

[VPN Detection with Machine Learning](https://github.com/z1ec/ML-AI-VPN-detection) applies the same skills to encrypted network traffic, with a dataset I collect myself.

## Credits

- G. Cohen, S. Afshar, J. Tapson, A. van Schaik. [EMNIST: an extension of MNIST to handwritten letters](https://arxiv.org/abs/1702.05373), 2017.
- J. Sueiras et al. [Handwritten characters database](https://github.com/sueiras/handwritting_characters_database), based on UNIPEN, GPL-3.0.
