# Vertical Search Engine for Recipes  
A simple vertical search engine focused on retrieving and ranking cooking recipes.

## Overview
This project implements a complete mini search engine pipeline specialized for **food recipes**.  
The system crawls recipe data from selected websites, processes and indexes the text, supports fast search with ranking, provides a simple web UI, and includes evaluation metrics for measuring search quality.

The project is organized into **5 modules**:

1. Data Crawling  
2. Text Processing & Inverted Index  
3. Query Processing & Ranking  
4. Web Interface  
5. System Evaluation  

---

## Module 1: Data Crawling

**Goal:** Collect recipe data automatically from 1–2 cooking websites.

**Tasks:**
- Select suitable websites (e.g., *dienmayxanh*, *monngonmoingay*).
- Implement crawlers:
  - `BeautifulSoup` for static HTML (dienmayxanh)
  - `Selenium` for dynamic pages (monngonmoingay)
- Save results in `JSON`.

**Output:** A dataset of recipe items (title, ingredients, steps, URL).

---

## Module 2: Text Processing & Inverted Index

**Goal:** Clean the crawled text and build a fast-searchable index.

**Tasks:**
- Text preprocessing:
  - Tokenization  
  - Lowercasing  
  - Stopword removal  
  - (Optional) Use `underthesea` for Vietnamese word segmentation  
- Build an **Inverted Index**:
  - Each term → list of documents containing it  
  - Store info such as `docID`, term frequency, positions  

**Output:** Cleaned dataset + inverted index for efficient retrieval.

---

## Module 3: Query Processing & Ranking

**Goal:** Take user search queries and return ranked recipe results.

**Tasks:**
- Preprocess user query (same pipeline as Module 2).
- Compute similarity using **Okapi BM25**.
- Add possible weighting for important fields:
  - Title  
  - Ingredients  
- Sort results by relevance score.

**Output:** A ranked list of recipes matching the user query.

---

## Module 4: Web Interface

**Goal:** Provide a simple demo website for recipe search.

**Features:**
- Built with **Flask**.
- Search page with input box.
- Results page:
  - Recipe title linking to source page  
  - Snippet with keyword highlighting  
  - Pagination for long result lists  

**Output:** A functional local web app to demonstrate end-to-end search.

---

## Module 5: System Evaluation

**Goal:** Measure the quality of the search engine.

**Tasks:**
- Create 15–20 sample search queries.
- For each query, manually label 5–10 relevant documents (ground truth).
- Compute evaluation metrics:
  - **Precision@10**
  - **MAP (Mean Average Precision)**
