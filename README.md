## App Review Topic Classification & Trend Analysis

This project uses Natural Language Processing (NLP) techniques to analyze user reviews from the **Swiggy** app on the Google Play Store. The goal is to classify reviews into meaningful topics, discover new themes dynamically, and generate trend reports over time.

## Project Objective

- Automatically categorize app reviews into predefined topics such as *Delivery Issues*, *Refund Problems*, *Rude Behavior*, etc.
- Dynamically discover new user concerns not covered by the existing topics.
- Generate a time-series trend report to monitor which issues are growing or shrinking in frequency.
- Help product or operations teams quickly identify what users are most concerned about.

## Dependencies

Install the required libraries before running the notebook:

```bash
pip install google-play-scraper pandas sentence-transformers faiss-cpu scikit-learn
```

Project Workflow
1. Review Collection

Google Play Store reviews are collected using the google-play-scraper library. The app ID used in this project is in.swiggy.android. Reviews are fetched on a per-day basis and tagged with the date they were collected.

2. Topic Classification

A set of predefined seed topics is encoded using a SentenceTransformer model (all-mpnet-base-v2). Each incoming review is compared against these topics using cosine similarity. If the similarity exceeds a certain threshold, the review is assigned to the closest topic.

3. Dynamic Topic Discovery

Reviews that do not match any existing topics are clustered using KMeans. For each cluster, a new topic is inferred based on a few representative examples. These new topics are added to the seed topic list, allowing the model to learn from incoming data.

4. Daily Simulation

A loop simulates review collection over multiple days (e.g., 30 days), fetching new reviews each day and classifying them. The seed topic list evolves over time as new topics are discovered and added.

5. Trend Report Generation

Once all reviews have been processed, a pivot table is generated showing the count of reviews per topic per day. This provides visibility into how specific issues or complaints change over time.


How to Run

Open the notebook in Google Colab or your preferred environment.

Follow the step-by-step execution, starting with installing dependencies and ending with trend report generation.

After execution, a CSV file named trend_report_new.csv will be saved containing the final results.

Files Included

app_review_trend_analysis.ipynb – Main notebook containing the code pipeline

trend_report_new.csv – Output file with topic trends over time

README.md – Project overview and documentation

Tech Stack

Python

Google Colab

NLP: SentenceTransformers

Machine Learning: KMeans clustering (scikit-learn)

Data Handling: pandas, faiss

Review Scraping: google-play-scraper
