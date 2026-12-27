# Task 1. First look

**When:** 28–30 December, about 4 hours.
**Result:** a program that recognizes digits without any training, and a number to beat.

## The idea

Take all the sevens and average them. You get a blurry "typical seven". Do this for all ten digits. To recognize a new image, find the typical digit it is closest to.

It is a simple method, and every later model will be compared with it. Companies start the same way: without a simple baseline, nobody can tell whether a complex model is worth its cost.

## Step 1. Set up (30 minutes)

```bash
uv init --bare
uv add numpy matplotlib torch torchvision ipykernel
```

Create `notebooks/01-first-look.ipynb` and pick the `.venv` kernel in VS Code.

## Step 2. Look at the data (1 hour)

1. Load the `digits` split of EMNIST with `torchvision.datasets.EMNIST` into `data/`. The download is about 0.5 GB.
2. Find out: how many images are there for training and for testing? What is the shape of one image? What are the smallest and largest values?
3. Draw 25 images in a 5 × 5 grid with their labels.
4. Do the digits look right? If not, work out what happened to them and fix it.
5. Save the grid to `docs/images/samples.png`.

## Step 3. The typical digit (1 hour)

1. For each digit, average all its **training** images. Draw the ten results in a row.
2. For one digit, compute the variance of every pixel and draw it as an image too.

The mean says what a pixel usually looks like. The variance says how much it changes from one person to another: take the distance from the mean, square it, average the squares. Compute it by hand once, then compare with `np.var`.

**Look closely:** where is the variance high, in the middle of the stroke or at its edges? Why?

Now watch [But what is a neural network?](https://www.3blue1brown.com/lessons/neural-networks). It uses the same digits.

## Step 4. The first classifier (1.5 hours)

1. Measure the distance between a test image and a typical digit: subtract, square, add up all pixels.
2. The digit with the smallest distance is the answer.
3. **Write down your guess for the accuracy.** Pure luck gives about 10%.
4. Run it on the whole test set. What share of the answers is correct?
5. Which digit is recognized worst? What is it confused with? Look at ten mistakes.

Comparing all images with all digits in one operation can use more than 1 GB of memory. Think about how to split the work.

## Done when

- [ ] `docs/images/samples.png` shows 25 digits the right way up
- [ ] there is a picture of the ten typical digits
- [ ] accuracy is measured on the test set, not on the training set
- [ ] you know the worst digit and have looked at its mistakes
- [ ] there is an entry in `docs/log.md`

## Questions to answer in the chat

1. What does the computer see instead of a picture?
2. Why do we compute the averages on one set of images and check on another?
3. Which digit is the hardest, and why?
4. What did you guess for the accuracy, and what did you get?
5. What can this method never learn, even with a million more images?
