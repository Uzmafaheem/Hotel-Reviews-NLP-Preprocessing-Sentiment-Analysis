# Hotel-Reviews-NLP-Preprocessing-Sentiment-Analysis
## Transforming Unstructured Text into Actionable Insights
 This project was developed as part of a Natural Language Processing (NLP) lab at TextInsight, a customer feedback analysis company. The goal is to clean, preprocess, and analyze hotel reviews to uncover trends in customer sentiment — identifying recurring issues in negative feedback and highlighting positive experiences for marketing.

### 🚀 Project Overview
Hotel review data is often messy and unstructured, containing typos, slang, and irrelevant words. To make it suitable for NLP algorithms, this project implements a complete text preprocessing pipeline.
By the end, the data is transformed into a structured, analyzable format ready for sentiment classification and trend discovery.
### Step 1: Text Cleaning and Tokenization
- Remove punctuation, special characters, and HTML tags.
- Convert text to lowercase for consistency.
- Tokenize reviews into sentences and words using NLTK.
- Create a reusable clean_text() function for standardized preprocessing.

### Step 2: Stopword Removal and Normalization
- Remove stopwords (e.g., “the”, “is”, “at”) using NLTK’s English corpus.
- Apply lemmatization with POS tagging to reduce words to their root forms.
- Compare token lists before and after normalization to observe data reduction.

### Step 3: N-gram Generation and Term Frequency Analysis
- Generate bigrams and trigrams to capture context-rich phrases (e.g., “front desk”, “room service”).
- Compute frequency distributions for unigrams, bigrams, and trigrams.
- Identify top keywords for positive vs. negative reviews.
- Optional: Visualize frequency distributions with matplotlib or wordcloud.

### Step 4: Sentiment Analysis
- Apply VADER (Valence Aware Dictionary and sEntiment Reasoner) from NLTK to compute sentiment scores for each review.
- Categorize reviews into:
    - 🟢 Positive (compound > 0.05)
    - 🔴 Negative (compound < -0.05)
    - ⚪ Neutral (otherwise)
- Compare predicted sentiments with actual customer ratings to evaluate performance.

### Step 5: Pipeline Evaluation
- Quantify vocabulary reduction after stopword removal and lemmatization.
- Measure token reduction percentage.
- Assess the effectiveness of preprocessing through improvements in sentiment classification accuracy.

### 🧠 Key Insights
- Preprocessing drastically reduces noise and redundant tokens, improving downstream model performance.
- Frequent terms in negative reviews (e.g., “dirty room”, “poor service”) help identify operational issues.
- Positive reviews highlight strengths such as “friendly staff” and “great location”.
- VADER achieves strong alignment with customer rating trends, validating preprocessing quality.

### 📈 Future Enhancements
- Integrate TF-IDF or Word2Vec for feature representation.
- Experiment with transformer-based sentiment models (e.g., BERT).
- Deploy an interactive dashboard to visualize sentiment distributions.
