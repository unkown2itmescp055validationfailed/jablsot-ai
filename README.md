## How to download and run

1. On this page, click **Releases** (on the right side).
2. Download **Jablsot-AI.pyz** only. You do not need the "Source code" files.
3. Install Python from https://www.python.org
4. Install the CPU version of PyTorch (smaller download, no graphics card needed):

       pip install torch --index-url https://download.pytorch.org/whl/cpu

5. Open a terminal in the folder where you downloaded the file and run:

       python Jablsot-AI.pyz

Type your question and press Enter. Type `q` to quit.

It needs about 5 GB of free RAM.
would like a 6 core cpu
## How to extract it (optional)

You do NOT need to extract the file to run it. Extract it only if you want
to see or change the code.

Jablsot-AI.pyz is a zip file. Inside it are 2 files:

- `__main__.py` – the code (tokenizer, model and chat)
- `model.pt` – the trained model

**Windows:** rename `Jablsot-AI.pyz` to `Jablsot-AI.zip`, right-click it and
choose **Extract All**.

**Linux / Mac:**

    mkdir jablsot && cd jablsot
    unzip ../Jablsot-AI.pyz

To run the extracted version, open a terminal in that folder and run:

    python __main__.py

ai was use to make the engine to run it a simple one
## Jablsot AI v2 – math, spelling and general knowledge

Jablsot AI v2 is about **7× better** than v1 on a 120-question school test (average of repeated runs):

| Section | v1 | v2 |
|---|---|---|
| Mathematics (50) | 2% | **50%** |
| Spelling (10) | 24% | **62%** |
| General Knowledge (20) | 1% | **8%** |
| Logical Reasoning (20) | 3% | **5%** |
| Jumbled Words (20) | 0% | 0% |
| **Total (120)** | **4%** | **28%** |

### What's new
- **Math:** addition, subtraction, multiplication and division with whole numbers, fractions and decimals, with steps (e.g. `23 × 47 = 23 × 40 + 23 × 7 = 920 + 161 = 1081`)
- **Spelling:** fixes typos in sentences (`I woud like to no the mening of slef` → `I would like to know the meaning of self`)
- **General knowledge:** trained on Wikipedia, Alpaca, Natural Questions, SciQ and SQuAD
- **Essays:** writes in essay form (the content is still weak)

### How to run (CPU, about 5 GB of free RAM)
1. Install Python from https://www.python.org
2. `pip install torch --index-url https://download.pytorch.org/whl/cpu`
3. `python Jablsot-AI-v2.pyz` (or `python Jablsot-AI-v2.pyz --q "What is 125 + 389?"`)

### Limits
694M parameters, trained from scratch on one AMD Radeon RX 9070. The base model is only partly pretrained, so it often gets facts wrong and cannot solve puzzles or jumbled words. Do not trust its answers for anything important.

Some training data (Alpaca, SciQ) is for non-commercial use only.
