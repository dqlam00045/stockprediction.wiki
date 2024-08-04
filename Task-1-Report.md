# Report for task 1 - Setup
I have uploaded the stockprediction file on my GitHub (see Code tab) and committed it.

Code testing was done using Google Colab environment, see image for the result: ![](https://files.catbox.moe/yc85gc.png)

The code works by first importing libraries and preparing the data. After that, the model is built using LSTM, a Dropout layer and a Dense layer. Trained by scaled historical data, the model then splits the data intro training and validation data. Then it can start making prediction and create a visualization through graphs.