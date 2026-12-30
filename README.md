# Can we see "eyes closed" in brain signals?

<!-- One or two sentences: what did you ask, and why is it interesting? -->
I wanted to find out what EEG can tell us by looking at how its frequencies change. I tested whether these changes can show if a person's eyes are open or closed, as a simple first step towards predicting behaviour from brain signals.

## Main results

- **Alpha power was about 6.3 times higher with eyes closed** (95% CI 3.8 to 10.4, 20 people).
- **A model can tell eyes open from eyes closed in new people with 80% accuracy.** Guessing gives 50%.

![Alpha power for each person, eyes open and closed](alpha_group.png)

## Data

[EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/) from PhysioNet. I used the first 20 of its 109 volunteers, with one minute of eyes open and one minute of eyes closed for each person. The recordings are not stored here. The first notebook downloads them.

## Method

1. Cleaned the signal: 60 Hz notch filter, 1-40 Hz band-pass filter, average reference.
2. Measured alpha power (8-13 Hz) at three electrodes at the back of the head (O1, Oz, O2).
3. Compared eyes closed with eyes open for each person, on a log scale.
4. Cut the recordings into 480 five-second windows, and trained a logistic regression on theta, alpha and beta power.

## Why I split the data by person

<!-- Explain data leakage in your own words, in 2-3 sentences. -->
I do not want the model to see any test data while training. Each person has 24 windows that look similar, so if the same person were in both the training and test sets, the score could be too high. This is called data leakage. I split the data by person, so the score shows how well the model works on new people.

| Model | Split by person | Shuffled windows (leaks) |
|---|---|---|
| Logistic regression | 0.80 | 0.82 |
| Random forest | 0.75 | 0.83 |

## Limitations

<!-- Two or three. Think about how many people there are, and who the model fails on. -->
- The dataset is small, with only 20 people, so the results may not be the same for a larger group.
- I only used three features (theta, alpha and beta power), so the model may miss other useful information in the EEG signal.

## How to run it

```bash
pip install -r requirements.txt
```

Then run the notebooks in this order:

1. `eeg_project_1_alpha.ipynb`: cleans the data and measures alpha
2. `day5_learning.ipynb`: trains and tests the model

## Credits

Data: Schalk et al. (2004), BCI2000, *IEEE Trans. Biomed. Eng.* 51(6); Goldberger et al. (2000), PhysioNet, *Circulation* 101(23).

I built this as a learning project, with guidance from an AI assistant.
