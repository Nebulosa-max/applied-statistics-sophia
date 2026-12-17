# Applied Statistics Assessment

This repository contains my Applied Statistics assessment for Winter 2026/27. The project uses the Iris dataset to explore and apply statistical concepts including probability distributions, correlation, independent-samples t-tests, and one-way analysis of variance (ANOVA).

The main analysis is contained in the Jupyter notebook `problems.ipynb`. The notebook combines Python code, statistical results, visualisations, and Markdown explanations so that the analysis and the reasoning behind it can be followed from beginning to end.

## Repository Contents

- `problems.ipynb` — main Jupyter notebook containing the four assessment problems, statistical analyses, visualisations, results, and interpretations.
- `requirements.txt` — Python packages required to reproduce the analysis.
- `README.md` — overview of the repository and instructions for running the project.
- `AGENTS.md` — guidance relating to the use of AI as a learning and programming aid during the assessment.
- `.gitignore` — specifies files that should not be tracked by Git.

## Dataset

The analysis uses the Iris dataset originally introduced by Ronald A. Fisher. The dataset contains measurements for 150 iris flowers belonging to three species:

- setosa
- versicolor
- virginica

Four measurements are available for each observation:

- sepal length
- sepal width
- petal length
- petal width

For this assessment, the analysis focuses primarily on `petal_length` and `petal_width`.

The dataset is loaded through `sklearn.datasets.load_iris`, so no external dataset file is required to run the notebook.

## Assessment Problems

### Problem 1 — Exploring Petal Length

The first problem investigates the distribution of petal length.

The analysis includes:

- a histogram of petal length for all 150 observations;
- a fitted normal distribution based on the sample mean and standard deviation;
- separate distributions for the three Iris species;
- calculation and comparison of the mean and standard deviation overall and within each species; and
- discussion of whether a normal distribution provides a reasonable model for petal length.

An important distinction is made between the distribution of petal length across the complete dataset and the distributions within individual species.

### Problem 2 — Correlation Between Petal Length and Petal Width

The second problem investigates the relationship between petal length and petal width using Pearson's correlation coefficient.

The analysis considers both:

- the correlation across all 150 flowers; and
- the correlation separately within setosa, versicolor, and virginica.

Scatter plots and fitted trend lines are used to visualise the relationships.

Comparing the overall correlation with the within-species correlations is important because a strong relationship in the complete dataset may partly reflect differences between the species rather than only the relationship between the two measurements within each species.

### Problem 3 — Comparing Species Using t-Tests

The third problem uses independent-samples t-tests to investigate whether the species differ in mean petal length and mean petal width.

Pairwise comparisons are performed for:

- setosa vs versicolor;
- setosa vs virginica; and
- versicolor vs virginica.

Welch's independent-samples t-test is used, avoiding the assumption that the compared populations have equal variances.

For each comparison, the notebook reports the t-statistic and p-value and evaluates the result using a significance level of:

α = 0.05

The null hypothesis states that the two species being compared have equal population means, while the alternative hypothesis states that their population means differ.

The results are interpreted in the context of the Iris species and also introduce the problem associated with conducting several separate hypothesis tests.

### Problem 4 — Comparing Species Using ANOVA

The final problem uses one-way analysis of variance (ANOVA) to compare mean petal length and mean petal width across all three species simultaneously.

For each variable:

- H₀: the population means are equal across all three species.
- H₁: at least one population mean differs.

The analysis reports the F-statistic and p-value and evaluates the results using a significance level of:

α = 0.05

Unlike the pairwise t-tests, ANOVA tests the three group means simultaneously. This is useful because repeatedly performing separate hypothesis tests increases the overall probability of making a Type I error.

ANOVA determines whether there is evidence of a difference somewhere among the group means, but the ANOVA result alone does not identify which particular groups differ. The conclusions are therefore considered alongside the pairwise results from Problem 3.

## Technologies

The project was developed using Python and Jupyter Notebook.

The principal Python packages used are:

- NumPy — numerical operations;
- pandas — organisation and presentation of data;
- Matplotlib — data visualisation;
- Seaborn — statistical visualisation;
- SciPy — probability distributions and statistical hypothesis tests;
- scikit-learn — access to the Iris dataset.

The required packages are listed in `requirements.txt`.

## Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/Nebulosa-max/applied-statistics-sophia.git

```

### 2. Enter the project directory

```bash
cd applied-statistics-sophia
```

### 3. Install the required packages

Ensure that Python and Jupyter Notebook are installed. Then install the required Python packages:

```bash
pip install -r requirements.txt
```

### 4. Open the notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open `problems.ipynb`.

Alternatively, the notebook can be opened and run directly in Visual Studio Code with the Jupyter extension installed.

### 5. Run the analysis

Run all cells in `problems.ipynb` from top to bottom. The notebook loads the Iris dataset directly through scikit-learn, so no external data files are required.

The notebook should reproduce all statistical results, tables, and visualisations used in the assessment.