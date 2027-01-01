# Task 2. First training

**When:** 1–4 January, about 5 hours in six short steps.
**Result:** a model that finds its own weights, written in NumPy. The number to beat is **81.5%**.

## The idea

In task 1 you wrote the rule yourself: compare with the average digit, all pixels matter equally. Now the model decides which pixels matter.

It repeats four actions:

1. **Guess:** give every digit a score.
2. **Measure:** turn the error into one number.
3. **Find the slope:** which way should each weight move to make the error smaller?
4. **Step:** move all weights a little that way.

Work in `notebooks/02-first-training.ipynb`. NumPy only, no `torch.nn`.

## In industry

Google described predicting ad clicks with a one-layer model of the same family. It made billions of predictions a day, and choosing the size of the step was one of the problems the team had to solve. [Paper](https://research.google.com/pubs/archive/41159.pdf)

## Step 1. Scores without a loop (45 minutes)

In task 1, two nested loops compared 40,000 images with 10 digits. One matrix multiplication does all of it at once.

1. Take the first 10,000 training images. Turn each one into a row of 784 numbers between 0 and 1. Call the table `X`.
2. Create weights `W` of shape (784, 10) and biases `b` of shape (10,), all zeros.
3. Compute the scores: `X @ W + b`.

**Weight:** how strongly one pixel speaks for one digit.
**Bias:** a starting bonus for a digit, whatever the image shows.

Before you run it: what shape will the result have? What does one row mean?

## Step 2. From scores to probabilities (45 minutes)

**Softmax** turns ten scores into ten probabilities that add up to 1: raise *e* to the power of each score, then divide by the sum of the row.

1. Write `softmax(scores)` for a whole table.
2. Check: scores `[2, 1, 0]` give about `[0.665, 0.245, 0.090]`.
3. Try `[1000, 0, 0]`. What goes wrong? Hint: subtracting the same number from all scores in a row does not change the answer.

## Step 3. One number for the error (30 minutes)

**Loss:** how badly the model is doing. Take the probability it gave to the **correct** digit, take the logarithm, change the sign, and average over all images.

- Probability 0.9 for the correct digit gives a loss of 0.1.
- Probability 0.1 gives a loss of 2.3.

Check: with all weights at zero, the loss must be 2.303. Why exactly this number?

## Step 4. The slope (1 hour)

**Gradient:** the derivative of the loss for every weight. It shows which way is uphill, so we step the opposite way.

For this model it is short:

- error = probabilities − correct answers, where a correct answer is a row of zeros with a 1 in the place of the right digit;
- gradient of `W` = `X` transposed, times the error, divided by the number of images;
- gradient of `b` = the average error for each digit.

In words: a weight changes more when its pixel is bright and the model was very wrong.

**Check it yourself.** Pick one weight for a pixel in the middle of the image. Increase it by 0.001, see how much the loss changes, and divide by 0.001. That is the derivative by definition, and it should almost match your gradient.

## Step 5. Training (1 hour)

1. Write the loop: scores, probabilities, loss, gradient, step. Use 100 steps and a learning rate of 0.1.
2. **Learning rate:** the size of the step.
3. Save the loss at every step and draw a chart.
4. **Write down your guess for the accuracy**, then measure it on the 40,000 test images.

## Step 6. Steps of different size (45 minutes)

1. Train again with learning rates 0.01, 0.1, 1 and 5. Start from zeros every time.
2. Draw all four loss curves on one chart and save it to `docs/images/learning-rate.png`.
3. Draw the ten columns of `W` as 28 × 28 images next to the average digits from task 1. What do bright and dark pixels mean now?

## Extra, if you enjoy it

Train on all 240,000 images in small random portions of 128. This is called **mini-batch** training, and it is how almost every neural network is trained. How much better does it get?

## Done when

- [ ] the loss starts at 2.303 and goes down
- [ ] the gradient passes the check from step 4
- [ ] test accuracy is higher than 81.5%
- [ ] the learning rate chart is saved
- [ ] there is an entry in `docs/log.md`
- [ ] the work is committed and pushed

## Questions to answer in the chat

1. What did the model learn that the average digit could not know?
2. What happens when the learning rate is too small? Too large?
3. Why do we look at the loss during training and not only at accuracy?
4. Accuracy by digit: did 5 get better? Is it still confused with 3?
5. What did you guess, and what did you get?

## Compare after you finish

<details>
<summary>Numbers from a reference run</summary>

10,000 images, 100 steps:

| Learning rate | Final loss | Test accuracy |
| --- | --- | --- |
| 0.01 | 1.46 | 80.1% |
| 0.1 | 0.54 | 87.3% |
| 1 | 0.29 | 91.4% |
| 5 | 0.48 | 91.5% |

All 240,000 images, mini-batches of 128, five passes, learning rate 0.1: 93.7%.

</details>
