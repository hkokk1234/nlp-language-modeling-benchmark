## Getting Started

1. Clone the repository.
2. Install the required Python dependencies:

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `nlp_language_modeling.ipynb` and run the cells sequentially.

## Dataset

The project uses the NLTK Treebank corpus. The notebook includes dataset download and preparation steps.

The language modeling experiments use 150 corpus files for training and the remaining 49 files for testing.
