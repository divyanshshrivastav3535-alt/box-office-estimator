# Domestic box office estimator

How closely can a film distributor estimate US and Canadian ticket sales before opening day? On 882 unseen films, linear regression cut the average error by **$11.41 million per film** compared with predicting the training average.

[View the notebook with saved outputs](box_office_project.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/divyanshshrivastav3535-alt/box-office-estimator/blob/main/box_office_project.ipynb) · [View the dataset](data/movies_project.csv)

## Results

The model uses production budget, summer and holiday release flags, sequel status and an R-rating flag. It learns from 2,057 films and sets negative estimates to zero before scoring.

| Method | Mean absolute error | Test R² |
| --- | ---: | ---: |
| Predict the training average | $41.07M | −0.003 |
| Linear regression | **$29.66M** | **0.403** |

## Where the estimate can miss

The average error rises with production budget, from 18.9 million dollars in the lowest band to 61.9 million in the highest. The estimator adds and subtracts one average error for the film’s budget band to give a planning range.

| Film | Estimate ($M) | Typical range ($M) | Actual gross ($M) |
| --- | ---: | ---: | ---: |
| Knock Off | 32 | 3–61 | 10.3 |
| End of Days | 107 | 45–169 | 66.9 |
| The Hangover | 51 | 22–80 | 277.3 |

*The Hangover* earned more than three times the upper estimate. The range describes past errors and offers no guaranteed coverage. The model has no information about word of mouth or advance ticket sales.

## Run the notebook

In Colab, choose **Runtime → Run all**. The notebook reads the CSV from this repository if no local copy is present. To estimate another release, call `domestic_estimate(budget_m, summer, holiday, sequel, rated_r)` with a budget in millions and four binary flags.

For local use, clone the repository, install the dependencies with `python -m pip install -r requirements.txt` and open `box_office_project.ipynb` in Jupyter. Keep the CSV in `data/`.

## Data

The supplied course dataset, `movies_project.csv`, contains 3,201 films. Cleaning retained 2,939 films with a title, positive domestic gross and a budget of at least $1 million. The split uses a random seed of 42. All figures are in US dollars without inflation adjustment.
