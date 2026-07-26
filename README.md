# 🤖 FAQ Chatbot — NLP-based Question Matching

A retrieval-based FAQ chatbot that matches a user's question to the most
relevant FAQ using **TF-IDF vectorization** and **cosine similarity**. Built
in two versions:

- **`faq_chatbot.html`** — a standalone, zero-dependency web UI (pure
  HTML/CSS/JavaScript). Everything runs client-side in the browser, no
  backend or internet connection required (aside from loading Google Fonts).
- **`notebook/FAQ_Chatbot.ipynb`** — a Python/Jupyter notebook version using
  **NLTK** for preprocessing (tokenization, stopword removal, lemmatization)
  and **scikit-learn** for TF-IDF + cosine similarity, with an optional
  **Gradio** chat UI.

## ✨ Features

- Collects FAQ question–answer pairs for a chosen topic (currently: a
  **BS Artificial Intelligence program** FAQ set — easy to swap for any
  other topic/product)
- Preprocesses text: lowercasing, punctuation removal, tokenization,
  stopword removal, lemmatization
- Matches user input to the closest FAQ using TF-IDF + cosine similarity
- Falls back gracefully with a "couldn't find a match" response when
  similarity is below a threshold
- Shows the matched question + similarity score for transparency
- Simple, distinctive chat UI ("Office Hours" chalkboard theme)

## 🚀 Running the web version

No installation needed — just open `faq_chatbot.html` directly in any
browser, or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/faq_chatbot.html
```

Or in VS Code, right-click `faq_chatbot.html` → **Open with Live Server**
(requires the Live Server extension).

## 🚀 Running the notebook version

```bash
pip install -r requirements.txt
jupyter notebook notebook/FAQ_Chatbot.ipynb
```

Then run all cells. The last cell launches an optional Gradio chat UI.

## 🛠️ How it works

1. **Collect FAQs** — a list of `(question, answer)` pairs for the target topic.
2. **Preprocess** — lowercase, strip punctuation, tokenize, remove stopwords,
   lemmatize both the stored FAQ questions and any incoming user question.
3. **Vectorize** — build TF-IDF vectors for all FAQ questions.
4. **Match** — transform the user's question into the same vector space and
   compute cosine similarity against every FAQ question.
5. **Respond** — return the answer for the highest-scoring FAQ, or a fallback
   message if no match clears the similarity threshold.

## 📁 Project structure

```
faq-chatbot/
├── faq_chatbot.html         # standalone web UI (HTML/CSS/JS)
├── notebook/
│   └── FAQ_Chatbot.ipynb    # Python/NLTK/scikit-learn version
├── requirements.txt
└── README.md
```

## 🔧 Customizing for your own topic/product

Replace the `faqs` list (in either the HTML `<script>` or the notebook's
Step 1) with your own question–answer pairs. No other code needs to change.

## 📄 License

MIT
