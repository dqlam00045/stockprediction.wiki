# This extension uses Reddit as a datapoint to create the prediction:

## Feature Engineering - Technical Indicators

compute_technical_indicators:

Drops missing values from the dataset.

Calculates various technical indicators (RSI, MACD, Bollinger Bands) and appends them to the data.

## Sentiment Analysis

get_reddit_sentiment:

Searches Reddit for posts in the specified subreddit containing the query.

Analyzes the sentiment of post titles using TextBlob and returns the average sentiment score.