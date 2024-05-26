# Report for task 1 - Setup
I have uploaded the stockprediction file on my GitHub (see Code tab) and committed it.

Code testing was done using Google Colab environment, see image for the result: ![](https://media.discordapp.net/attachments/733146564717182977/1244321385392636017/image.png?ex=6654b018&is=66535e98&hm=3baeb91690fe6d4699676c74f86ae069f4bac5902a9193138cb3d3ccb6e176a8&=&format=webp&quality=lossless&width=1385&height=662)

The code works by first importing libraries and preparing the data. After that, the model is built using LSTM, a Dropout layer and a Dense layer. Trained by scaled historical data, the model then splits the data intro training and validation data. Then it can start making prediction and create a visualization through graphs.