# Movie-Plot-Narrative-Similarity
Genre is dead. This prototype matches movies by narrative structure using transformer embeddings and cosine similarity
# 🎬 Beyond Genre: Finding Movies by Their Story DNA
### Narrative Structure Analysis using Sentence Transformers & Cosine Similarity

> *Genre says "Action." This project says "find me another movie where an unlikely hero reluctantly saves the world in the third act."*

**Author:** Tariro Kureva | BAN 629-22

---

## 💡 The Problem with Genre-Based Recommendations
Netflix has 15,000+ titles. Genre tags like "Action" or "Drama" are too broad to capture what actually makes two movies feel alike. Two films can share a genre but feel completely different — and two films from different genres can share the exact same emotional arc.

This project builds a prototype that matches movies not by genre, but by **narrative DNA** — the actual structure of their story.

---

## 💥 Key Stats

| Stat | Value |
|------|-------|
| 📚 Dataset | Wikipedia Movie Plots |
| 🎥 Movies analyzed | 1,000 (sampled) |
| 🧠 Model | SentenceTransformer `all-MiniLM-L6-v2` |
| ✂️ Plot segments per movie | 3 (Beginning · Middle · End) |
| 📐 Similarity metric | Cosine similarity |
| 🎯 Use case | Content acquisition & recommendation |

---

## 🧬 How It Works — The Story DNA Pipeline

```
Wikipedia Movie Plots dataset
        ↓
Clean & preprocess plot text
(lowercase, remove punctuation, URLs, HTML)
        ↓
Split each plot into 3 equal segments
   ├── Beginning (setup & hook)
   ├── Middle (conflict & development)
   └── End (resolution & conclusion)
        ↓
Generate embeddings using SentenceTransformer
(all-MiniLM-L6-v2)
        ↓
Calculate cosine similarity per segment
against a query movie
        ↓
Rank & return Top-5 most narratively similar films
```

---

## 🔑 Key Findings

### 1. Story structure is measurable
By splitting plots into beginning, middle and end segments and embedding each separately, the model can quantify how similar two movies are at each narrative stage — not just overall.

### 2. Narrative similarity ≠ genre similarity
Films from completely different genres can share nearly identical story arcs. A war film and a sports drama can have the same underdog-rises structure — this system finds those connections that genre tags miss.

### 3. Similarity distributions vary across plot segments
The distribution of cosine similarity scores differs across beginning, middle and end segments — some narrative elements (like plot beginnings) tend to be more unique, while central conflicts show more commonality across films.

### 4. The prototype is acquisition-ready
The system successfully identifies the top 5 narratively similar films for any query movie — providing content teams with a prioritized list of potential licensing targets.

---

## 🎯 Business Applications

### For streaming platforms (Netflix, HBO, Disney+):
- **Content Acquisition** — identify films that mirror the narrative structure of your top-performing titles before licensing
- **Smarter Recommendations** — go beyond "because you watched X" to "because this film's story arc matches what you loved about X"
- **Gap Analysis** — find narrative structures that are popular but underrepresented in your catalogue

---

## 💡 Business Recommendations

**1. Integrate with top-performing titles**
Analyze your 20 most-watched films. For each, generate the top 5–10 narratively similar films across all 3 plot segments to create a prioritized acquisition shortlist.

**2. Validate with content strategists**
Run a pilot where content teams review the narrative matches qualitatively — refine the model based on their feedback before scaling.

**3. Correlate with engagement metrics**
Test whether narratively similar acquisitions drive higher watch time and completion rates compared to genre-matched acquisitions.

---

## ⚠️ Limitations
- Plot segmentation is length-based — not semantic. Actual narrative turning points don't always fall at the 33% and 66% marks
- `all-MiniLM-L6-v2` is efficient but not cinema-specific — models trained on screenplays could capture nuance better
- Analysis relies solely on plot text — no ratings, box office, or audience data incorporated
- Prototype scale of 1,000 movies — production deployment requires full dataset and continuous updates

---

## 🔧 Tools & Libraries
- Python
- Pandas / NumPy
- SentenceTransformers (`all-MiniLM-L6-v2`)
- Scikit-learn (cosine_similarity)
- PyTorch
- Matplotlib / Seaborn

---

## 📁 Files
| File | Description |
|------|-------------|
| `BAN_629_22_Demo.ipynb` | Full Jupyter notebook with pipeline and analysis |

---

## 🔗 Related Projects
👉 [IMDB Sentiment Analysis — NLP & Machine Learning](https://github.com/Tariro-Kureva/IMDB-Sentiment-Analysis-NLP)
👉 [MovieLens Rating Analysis — Collaborative Filtering](https://github.com/Tariro-Kureva/MovieLens-Rating-Analysis)
👉 [IBM HR Analytics — K-Means Clustering](https://github.com/Tariro-Kureva/IBM-HR-Analytics-Clustering)
👉 [Extreme Disaster Events in Southern Africa — Power BI](https://github.com/Tariro-Kureva/Extreme-disaster-events-Southern-Africa)

---

*Last updated: April 2026*

