# Programming Language and Interpreter:
Python version 3.x is required (preferably Python 3.8 or 3.9 for better compatibility and performance).
# Dependencies:
* 	pandas: For data manipulation and CSV file reading. You can install it using pip install pandas.
* 	matplotlib: For plotting graphs. You can install it using pip install matplotlib.
* 	statsmodels: For performing statistical models like OLS regression. You can install it using pip install statsmodels.
*  	matplotlib: For plotting graphs. You can install it using pip install matplotlib.
# File Path:
•  The variable file_path is set to '../Portugal/Portugal_plot.csv', which means you need a file named Portugal_plot.csv located in the Portugal folder one level above the current script directory. Make sure that the path is correct and the CSV file exists.
# CSV File Content:
## The CSV file should contain the following columns:
*       Date: Contains date data in the format %Y/%m/%d (e.g., 2021/01/01).
* 	Actual: Contains actual daily confirmed cases.
* 	Prediction: Contains predicted daily confirmed cases (might have missing values).
# Running Environment:
* You can use an Integrated Development Environment (IDE) such as PyCharm (as you mentioned you are using PyCharm), Jupyter Notebook, VS Code, or a command-line terminal to run this code.
* Ensure your Python environment is properly set up and all required libraries are installed.
# Considerations:
* Date Format: Ensure the Date column in the CSV file matches the date format specified in the code (%Y/%m/%d).
* 	Plot Display: In some environments (like non-Jupyter ones), you may need to call plt.show() to display the plot properly.

