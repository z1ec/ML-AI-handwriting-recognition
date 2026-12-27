# Roadmap: 28 December 2026 – 14 January 2027

**Goal:** understand how a model learns, by training several of them, each a little smarter than the last.

About 30 hours in total. Every stage follows the same order: a problem, my own attempt, the theory I was missing, a better version, a number.

## Stage 1. First look (28–30 December, 4 hours)

- **Problem:** recognize a digit without any training, by comparing it with the average digit.
- **In industry:** the data comes from NIST, the US standards institute. Shared datasets let teams compare methods fairly.
- **Learn on the way:** images as arrays, NumPy, mean and variance, accuracy, train and test data.
- **Done when:** there is a picture of the data and a first accuracy.

## Stage 2. First training (31 December – 3 January, 5 hours)

- **Problem:** beat stage 1 with a one-layer model that learns its own weights. NumPy only.
- **In industry:** a team at AT&T Bell Labs trained a network to read handwritten ZIP codes in 1989. [History of LeNet](https://en.wikipedia.org/wiki/LeNet)
- **Learn on the way:** weights, probability, softmax, loss, gradient descent, learning rate.
- **Done when:** the loss goes down on a chart and I can explain every line of the training loop.

## Stage 3. Neural network (4–6 January, 5 hours)

- **Problem:** repeat stage 2 in PyTorch, then add a hidden layer and beat it.
- **In industry:** Uber moved arrival time prediction from XGBoost to a neural network when the old model could not grow any further. [Article](https://www.uber.com/en-US/blog/deepeta-how-uber-predicts-arrival-times/)
- **Learn on the way:** tensors, autograd, Dataset and DataLoader, batches, overfitting, training on a Mac GPU.
- **Done when:** both versions are compared on the same test data.

## Stage 4. Letters (7–9 January, 6 hours)

- **Problem:** 47 classes instead of 10. Build a convolutional network.
- **In industry:** LeNet-5, a convolutional network, was the core of a commercial system that read millions of bank checks. [Paper](https://gwern.net/doc/ai/nn/cnn/1998-lecun.pdf)
- **Learn on the way:** convolution, pooling, dropout, confusion matrix.
- **Done when:** I know which characters the model mixes up, and why.

## Stage 5. Keyboard (10–11 January, 5 hours)

- **Problem:** 93 ASCII characters, but few examples: 2,962 images of `e` and only 42 of the backtick.
- **In industry:** Google added handwriting input for more than 100 languages to its keyboard. [Article](https://research.google/blog/rnn-based-handwriting-recognition-in-gboard/)
- **Learn on the way:** transfer learning, rare classes, precision and recall, data augmentation.
- **Done when:** training from scratch is compared with starting from the stage 4 model.

## Stage 6. Demo (12–14 January, 5 hours)

- **Problem:** draw a character in the browser and get an answer. My own handwriting will be harder than the test set.
- **In industry:** Google brings touch input from different phones to one common form before the model sees it. The demo needs the same step. [Article](https://research.google/blog/rnn-based-handwriting-recognition-in-gboard/)
- **Learn on the way:** saving a model, preparing input the same way in training and in the demo, data shift.
- **Done when:** the demo works and the README shows all results.

## If time runs short

Skip stage 5 first. Stages 1–4 and the demo already make a complete project.

## Watch

3Blue1Brown explains neural networks on this very problem, handwritten digits:

- before stage 2: [But what is a neural network?](https://www.3blue1brown.com/lessons/neural-networks)
- during stage 2: the next lesson, on gradient descent
