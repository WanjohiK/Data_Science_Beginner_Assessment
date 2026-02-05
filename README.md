
# Data Science | AI | ML - Assessment

This repository contains a Jupyter notebook for the assessment of Data Science, AI, and Machine Learning topics. The notebook includes tasks related to basic data manipulation, function creation, and handling datasets.

## Notebook Overview

### Question 1: Calculate Mean
- **Objective**: Write a function to calculate the mean of a list of numbers.
- **Solution**: A function is implemented to calculate the mean of a dataset using the faster method, with the help of the `pandas` library. The dataset is first converted into a DataFrame, and then the `.mean()` method is applied to calculate the mean.

### Question 2: Load a CSV File
- **Objective**: Create a function that loads a CSV file and returns a pandas DataFrame.
- **Solution**: A simple function is created that takes the file path of a CSV as input and uses `pandas.read_csv()` to load the file into a DataFrame.

## Requirements
- Python 3.x
- Pandas library

You can install the required library using pip:
```bash
pip install pandas
```

## How to Use the Notebook

1. **Clone the Repository** (or download the notebook file):
   ```bash
   git clone <repository_url>
   ```

2. **Open the Jupyter Notebook**:
   - Launch Jupyter Notebook and open the `Data_Science___AI___ML_Assessment.ipynb` file.

3. **Run the Notebook**:
   - Execute each cell in the notebook to see the results of the tasks.

4. **CSV File**:
   - For Question 2, you may need to provide a CSV file (e.g., `housing_data.csv`). Ensure the file is located in the same directory as the notebook or adjust the file path in the code.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
