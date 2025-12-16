Call of Duty Mobile Reviews Analysis Project
=============================================

This project performs comprehensive analysis on Call of Duty Mobile reviews dataset from Kaggle, including sentiment analysis, natural language processing, gaming insights, and recommendation systems.

Dataset Information
-------------------
Source: Kaggle - Call of Duty Mobile Reviews Dataset
Link: https://www.kaggle.com/datasets/kanchana1990/call-of-duty-mobile-reviews-dataset
Size: 50,000 reviews
Columns: userName, content, score

Project Features
----------------
1. Sentiment Analysis
   - Analyze user sentiments to understand positive, negative, or neutral feedback
   - Uses VADER sentiment analyzer for social media text
   - Compares score-based sentiment with VADER sentiment analysis

2. Natural Language Processing (NLP)
   - Text preprocessing and cleaning
   - Topic modeling using Latent Dirichlet Allocation (LDA)
   - Keyword extraction and word cloud visualization
   - Text classification using machine learning models

3. Gaming Insights
   - Identify common themes in user feedback
   - Extract most common words in positive and negative reviews
   - Topic analysis by sentiment to understand user concerns
   - Help game developers improve features based on feedback

4. Recommendation Systems
   - Content-based filtering to find similar users
   - User preference matching based on review content
   - Cosine similarity for user recommendations

5. Score Prediction
   - Machine learning model to predict review scores from text
   - Random Forest Regressor for score prediction
   - Model performance evaluation


Process:
-----

   - Step 0: Install required packages
   - Step 1: Import libraries
   - Step 2: Load and explore dataset
   - Step 3: Data preprocessing
   - Step 4: Exploratory data analysis
   - Step 5: Text preprocessing for NLP
   - Step 6: VADER sentiment analysis
   - Step 7: Compare sentiment methods
   - Step 8: Keyword extraction and word clouds
   - Step 9: Topic modeling
   - Step 10: Gaming insights
   - Step 11: Text classification models
   - Step 12: Recommendation system
   - Step 13: Score prediction
   - Step 14: Summary and findings

The notebook will generate:
   - Data visualizations (charts and graphs)
   - Word clouds for positive and negative reviews
   - Classification model performance metrics
   - Topic modeling results
   - Gaming insights and recommendations

File Structure
--------------
Call_Of_duty_reviews/
    call.ipynb                         
    call_of_duty_reviews_50000.csv      -
  
Dependencies
------------
- pandas: Data manipulation and analysis
- numpy: Numerical computing
- matplotlib: Plotting and visualization
- seaborn: Statistical data visualization
- nltk: Natural language processing
- wordcloud: Word cloud generation
- vaderSentiment: Sentiment analysis
- scikit-learn: Machine learning models

Key Results
-----------
The analysis provides:
- Sentiment distribution across all reviews
- Most common words and themes in positive/negative reviews
- Topic clusters identifying main discussion points
- Machine learning models for automated sentiment classification
- User recommendation system based on review preferences
- Score prediction model accuracy metrics



