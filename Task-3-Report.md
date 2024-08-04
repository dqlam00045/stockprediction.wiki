# Creating a chart to visualize stock price

## plot_candlestick function:

Purpose: This function creates and displays an interactive candlestick chart using Plotly.

Parameters:
data: A DataFrame containing stock market data with columns Open, High, Low, and Close. These columns represent the opening price, highest price, lowest price, and closing price of a stock, respectively.

ticker: The stock ticker symbol, which is used in the title of the chart.

Functionality:
go.Candlestick creates a candlestick trace using the provided data columns.

fig.update_layout configures the layout of the plot, including the title, axis labels, and visibility of the range slider.

fig.show() displays the interactive chart

## plot_boxplot:

Purpose: This function creates and displays a static boxplot chart using Matplotlib.

Parameters:
data: A DataFrame containing stock market data.

feature_columns: A list of column names (features) from the DataFrame that you want to include in the boxplot.

Functionality:
plt.figure creates a new figure with the specified size.

data[feature_columns].boxplot() generates the boxplot for the specified features in the DataFrame.

plt.title, plt.xlabel, and plt.ylabel set the title and axis labels of the plot.

plt.show() displays the static plot.