Here is a clean and professional `README.md` file you can use for your GitHub repository. It explains what your project does, its features, and how to run it.

---

# Student Marks Analyzer

A simple Python-based tool that uses the **NumPy** library to analyze and grade student marks. This project allows users to input marks for multiple students, calculates key statistical metrics, and automatically assigns a grade based on their average score.

## Features

* **Interactive Input:** Prompts the user to enter student names and their respective marks (separated by spaces).
* **NumPy Integration:** Converts the input strings into NumPy arrays for efficient mathematical operations.
* **Statistical Analysis:** Automatically calculates and displays the following for each student:
* Total Marks
* Maximum Marks
* Minimum Marks
* Average Marks


* **Automated Grading System:** Assigns a grade based on the calculated average:
* **A:** 90 and above
* **B:** 70 to 89
* **C:** 50 to 69
* **Fail:** Below 50



## Prerequisites

To run this project, you will need Python installed on your system along with the NumPy library.

You can install NumPy using pip:

```bash
pip install numpy

```

## How to Use

1. Clone this repository to your local machine.
2. Open the Jupyter Notebook (`Minor Project 1.ipynb`) in your preferred environment (e.g., JupyterLab, Google Colab, or VS Code).
3. Run the cell containing the script.
4. Follow the on-screen prompts to enter the names and marks for three students.

### Example Interaction

```text
Enter the name of the student 1: Parth
Enter the marks of student 1 seperated by space: 100 99 98 97 96 95
 marks of student 1 is [100  99  98  97  96  95]

... [Input for other students] ...

Total marks of Parth is 585
Maximum marks of Parth is 100
Minimum marks of Parth is 95
Average marks of Parth is 97.5
 Grade of Parth is A

```

## Technologies Used

* **Python 3:** Core programming language.
* **NumPy:** Used for array creation and mathematical computations (`sum()`, `max()`, `min()`, `mean()`).
* **Jupyter Notebook:** Development and execution environment.
