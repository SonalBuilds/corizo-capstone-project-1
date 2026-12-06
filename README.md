NHANES Body Measurements Analysis Using NumPy

Project Overview

This project explores and analyses multidimensional body measurement data from the National Health and Nutrition Examination Survey (NHANES).

The main objective is to use Python and NumPy to perform matrix operations, statistical analysis, data visualisation and correlation analysis on adult male and female body measurements.

Objectives

- Load and manipulate multidimensional data using NumPy.
- Compare male and female weight distributions.
- Calculate descriptive statistical measures.
- Calculate Body Mass Index (BMI).
- Standardise female measurements using Z-scores.
- Analyse relationships between height, weight, waist, hip and BMI.
- Calculate Pearson and Spearman correlation coefficients.
- Compare Waist-to-Height Ratio (WHtR) and Waist-to-Hip Ratio (WHR).
- Identify participants with the lowest and highest BMI values.

Dataset

The project uses adult male and female NHANES body measurement datasets.

Data sources:

- "NHANES Adult Male Dataset" (https://raw.githubusercontent.com/gagolews/teaching-data/master/marek/nhanes_adult_male_bmx_2020.csv)
- "NHANES Adult Female Dataset" (https://raw.githubusercontent.com/gagolews/teaching-data/master/marek/nhanes_adult_female_bmx_2020.csv)

The datasets contain the following measurements:

- Weight
- Height
- Upper arm length
- Upper leg length
- Arm circumference
- Hip circumference
- Waist circumference

Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook / Google Colab

Project Workflow

1. Data Loading

Import the male and female datasets and store them as NumPy matrices.

2. Data Visualisation

Create histograms and boxplots to compare male and female weight distributions.

3. Statistical Analysis

Calculate measures of location, dispersion and shape to understand the distributions.

4. BMI Calculation

Calculate BMI and add it as an additional column to the female measurement matrix.

5. Data Standardisation

Apply Z-score standardisation to the female measurement data.

6. Correlation Analysis

Visualise relationships using pairplots and calculate Pearson and Spearman correlations.

7. Body Measurement Ratios

Calculate Waist-to-Height Ratio and Waist-to-Hip Ratio for male and female participants.

8. BMI Comparison

Identify and examine the five participants with the lowest and highest BMI values.

Repository Contents

File| Description
"Corizo_Capstone_Project_1_NHANES.ipynb"| Complete project notebook containing Python code, analysis and visualisations
"README.md"| Project documentation

How to Run the Project

1. Open "Google Colab" (https://colab.research.google.com/).
2. Download the ".ipynb" notebook from this repository.
3. Upload the notebook to Google Colab.
4. Run the notebook cells sequentially.
5. Ensure you have an internet connection to load the datasets.

Learning Outcomes

Through this project, I explored:

- Multidimensional NumPy arrays and matrix manipulation.
- Descriptive statistics and data distribution.
- Data visualisation techniques.
- Data standardisation.
- Correlation analysis.
- Anthropometric measurements and health-related ratios.

Acknowledgement

This project was completed as part of Corizo Capstone Project 1 – Working with NumPy Matrices (Multidimensional Data).

Author: SonalBuilds
