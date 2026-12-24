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
