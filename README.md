# Video Game Review Tool

A sentiment-style score prediction tool that learns from video game review text in the scraped CSV files and predicts a score for new review phrases.

## At a glance

| Item | Details |
| --- | --- |
| Problem | Predict a review score from the text of a video game review |
| Data | data2017.csv, data2018.csv, and data2019.csv, each used in the notebook as review text with a score column |
| Approach | Tokenize and pad review text, then train a Keras Sequential model with an embedding layer |
| Stack | Python, NumPy, pandas, TensorFlow/Keras, and scikit-learn, as imported in CPE_646_Final_Project.ipynb |
| Status | Notebook, ReviewScraper.py, and the three CSV files are present; no README or requirements file was present at inspection |

## Workflow

```mermaid
flowchart LR
    A[ReviewScraper.py] --> B[data2017.csv, data2018.csv, data2019.csv]
    B --> C[Load and filter placeholder reviews]
    C --> D[Tokenize and pad review text]
    D --> E[Train Keras embedding model]
    E --> F[Evaluate and predict scores for test phrases]
```

## Approach

- ReviewScraper.py is the Python review scraper included in the repository.
- The notebook loads data2017.csv, data2018.csv, and data2019.csv and removes rows whose review is "Quotation forthcoming.".
- The three yearly datasets are concatenated, review text is tokenized with a Keras Tokenizer, and sequences are padded to a common length.
- Data is split with train_test_split using test_size=.2, and scores are scaled by dividing by 100.
- The model is a Keras Sequential network: Embedding, Flatten, Dense(64, relu), Dropout(.3), Dense(8, sigmoid), Dropout(.2), and Dense(1, relu), compiled with mean_squared_logarithmic_error and trained for 7 epochs.

## Results

Results are in the notebook.

## How to run

1. Clone this repository.
2. No requirements file is present, so notebooks run in Jupyter with the imported packages available: numpy, pandas, tensorflow/keras, and scikit-learn.
3. Open CPE_646_Final_Project.ipynb in Jupyter.
4. Run the notebook cells in order; it reads ./data2017.csv, ./data2018.csv, and ./data2019.csv from the same folder.
5. The notebook evaluates the model on the held-out split and predicts scores for three example test phrases.

## Limitations

- This is a course final project, as reflected in the notebook filename CPE_646_Final_Project.ipynb, rather than a production service.
- Data is limited to the three yearly CSV files included in the repository.
- No printed evaluation numbers are visible in the committed notebook, so results must be obtained by running it.

## Author

Swapnali Patki - Data Scientist / ML Engineer - https://www.linkedin.com/in/swapnali-patki/
