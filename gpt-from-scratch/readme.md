# GPT from Scratch

A small GPT built in **PyTorch** and trained on Shakespeare. It writes one character at a time. I built it to understand how large language models work inside, step by step, with Claude as my tutor.

![Sample of the model's writing](images/sample.png)

## Key results

- **147,457 parameters**, trained on **1.1 million characters** of Shakespeare.
- Training loss fell from **4.29** to **1.55** in 5,000 steps (guessing at random scores 4.17).
- It learned to spell character names, use capitals and colons for speakers, and lay text out like a play. Nobody gave it these rules.

## How it works

1. **Batch:** Random pieces of text are stored as character numbers. There are two tables: the input, and the correct next characters.
2. **Character vectors:** Each character becomes a list of 64 numbers that describes it.
3. **Position vectors:** Each position has its own list too, so the model knows that H comes before e in "Hello". The two lists are added together.
4. **Attention:** Each list is multiplied by three trained tables to make a Query, a Key and a Value.
   - Query and Key are multiplied to give scores.
   - A mask hides the later characters, so the model cannot see the answer.
   - Softmax turns the scores into weights, which are used to average the Values.
   - Four heads do this side by side.
5. **Feed-forward:** Two layers with ReLU between them process each character separately.
6. **Blocks:** Attention and feed-forward form one block, and the model has three. Shortcuts and layer norm keep training stable.
7. **Prediction:** A final layer scores each of the 65 possible next characters, and softmax turns the scores into chances.
8. **Training:** The chances are compared with the correct characters to calculate the loss, which is used to update every table in the model.

## Settings

| Setting | Value |
|---|---|
| Characters seen at once | 32 |
| Numbers per character | 64 |
| Attention heads | 4 |
| Blocks | 3 |
| Batch size | 64 |
| Optimiser | AdamW, learning rate 0.001 |
| Training steps | 5,000 |

## What I learnt

**A result that looks too good needs checking.** In an early test version, the loss dropped to 1.30. The model was looking at the next character, which was the answer it had to predict. After I added the mask, the honest loss was 2.4. This is data leakage, and it can happen in any machine learning project.

## Limitations

- The text has the style of Shakespeare but does not make sense. The model is very small and sees only 32 characters at a time.
- The loss is measured on training text. I have not yet tested the model on text it has never seen.

## Run it

Open `notebooks/notebook.ipynb` in Google Colab and choose **Runtime → Run all**. It downloads the text by itself and runs on a normal CPU in a few minutes. To try your own start, change `prompt` in the last cell.

## Repository

```
notebooks/   the full model, training and text generation
images/      sample of the model's writing
```

**Data:** [Tiny Shakespeare, by Andrej Karpathy](https://github.com/karpathy/char-rnn/tree/master/data/tinyshakespeare) · **Author:** Usman Badar
