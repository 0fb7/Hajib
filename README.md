# 🛡️ Hajib (حاجب)

**Hide confidential information before sending text to a cloud AI.**

Many companies don't let employees use ChatGPT or Claude, because a pasted email or contract can leak client names, budgets or bank accounts. Hajib (Arabic for "gatekeeper") takes a text or a file and gives back the same text with the secrets replaced by `...`. The safe version can then be sent to a cloud model.

It works with Arabic and English, and uses the pretrained model [Qwen/Qwen3-4B](https://huggingface.co/Qwen/Qwen3-4B) without any extra training.

![Before and after example](images/fig_example.png)

## Features

* Paste a text or upload a `.txt`, `.pdf` or `.docx` file
* Hides names, companies, projects, amounts, percentages, emails, phones, IBANs and ID numbers
* Reads Arabic PDFs in the right order, also when they mix Arabic, English and numbers
* Lets you add your own words that must always be hidden
* Shows a table of what was hidden and which layer found it
* Gradio interface that supports Arabic direction

## How it works

![Workflow](images/fig_workflow.png)

1. **Regex** finds things with a fixed shape, such as amounts, emails, phones and IBANs.
2. **Qwen3-4B** finds names, companies and projects, and returns them as a JSON list.
3. **The user's list** adds words that must always be hidden.

Python then replaces every secret with `...`, and the model checks the result once more. The model only lists the secrets. It never rewrites the text, so the other sentences stay as they were.

## Requirements

**Hardware**

* A GPU. The project was tested on the free Colab T4 (16 GB).
* About 8 GB of free disk space for the model
* Internet for the first run, to download the model

**Software**

* Python 3.10 or newer (Colab already has it)
* The packages below, all listed in `requirements.txt`

| Package | Used for |
|---|---|
| `torch` | running the model |
| `transformers` (4.56 or newer) | loading Qwen3-4B |
| `accelerate` | placing the model on the GPU |
| `gradio` | the app interface |
| `pdfplumber` | reading PDF files |
| `python-docx` | reading Word files |
| `pandas` | the results tables |
| `notebook` | opening the notebook on your own machine |

You don't need an API key or a Hugging Face token. A token warning in Colab is normal and can be ignored.

## How to run

### Option 1: Google Colab (easiest, tested)

1. Download `Hajib.ipynb` from this repo.
2. Open [Google Colab](https://colab.research.google.com/) and choose File > Upload notebook.
3. Choose the GPU: Runtime > Change runtime type > T4 GPU.
4. Click Runtime > Run all. The first cell installs the packages, then the model is downloaded.
5. Open the Gradio link printed by the last code cell.

### Option 2: your own machine (not tested)

You need an NVIDIA GPU. Install the CUDA version of PyTorch first from [pytorch.org](https://pytorch.org/get-started/locally/), then run this inside the project folder:

```
pip install -r requirements.txt
jupyter notebook Hajib.ipynb
```

Change `demo.launch(share=True)` to `demo.launch()` in the last code cell so the app stays on your machine, then run all the cells.

### Try it

1. Paste a text, or upload `test_docs/alfaris_memo.pdf`.
2. Add any words you always want hidden (optional).
3. Click the button **احجب المعلومات السرية** (hide the confidential information).
4. Read the safe text before you use it.

## Screenshots

| Upload a file | Safe text |
|---|---|
| ![Uploading a PDF](images/app_upload.png) | ![The redacted text](images/app_output.png) |

## Results

Measured on 16 short tests with 39 secrets, on a free Colab T4 GPU:

| Version | Secrets hidden | Words hidden by mistake | Correct tests |
|---|---|---|---|
| Regex only | 22 / 39 (56%) | 0 | 6 / 16 |
| Regex + prompt v1 | 38 / 39 (97%) | 4 | 13 / 16 |
| **Regex + prompt v2 (final)** | **39 / 39 (100%)** | **2** | **14 / 16** |

A test is correct only if nothing leaked and nothing useful was hidden. The final version takes about 2.5 seconds per short test. On a fictional memo of two pages it hid all 41 secrets, and a few general labels were also hidden in the PDF version.

The test set is small and I used some of its mistakes to improve the prompt, so expect lower results on new documents.

## Limitations

* **It can miss a secret. Always read the output before sending it.**
* It sometimes hides general phrases, such as "صفقة الاستحواذ" (the acquisition deal).
* Scanned PDFs are not supported, because they have no text to read.
* A document of two pages takes about one minute on a T4.
* **Don't use the Colab demo with real confidential documents.** Colab runs on Google's servers, and `share=True` opens a public link. For real data, run the notebook on your own GPU machine and use `demo.launch()` without `share=True`.

## Future work

![Planned gateway](images/fig_future.png)

* Put Hajib as a gateway in front of the AI tool a company already uses
* Use numbered tags such as `[COMPANY_1]`, so the real names can be put back into the answer
* Add OCR for scanned files
* Train a smaller and faster model on Arabic documents

## Project files

```
├── Hajib.ipynb        the full project: code, tests and app
├── requirements.txt   the Python packages
├── images/            figures and screenshots
└── test_docs/         a fictional memo (PDF and TXT) and its answer key
```

## Credits

* Model: [Qwen3-4B](https://huggingface.co/Qwen/Qwen3-4B) by the Qwen team (Apache 2.0)
* Built as a Deep Learning mini project. The notebook structure follows the course workshop notebooks.
* I used Claude to help me write and debug parts of the code.

All names, companies and numbers in the examples and test files are fictional.
