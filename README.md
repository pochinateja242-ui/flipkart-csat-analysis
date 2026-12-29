# Flipkart Customer Support Satisfaction

This project evaluates whether information available at first response can identify support interactions likely to receive a customer satisfaction (CSAT) score of 1 or 2 out of 5. The proposed use is to prioritize a limited follow-up queue.

## Project files

- [Executed ML submission notebook](Flipkart_CSAT.ipynb) covers the data audit, preparation, exploratory analysis, model comparison, evaluation and recommendations.
- [Results brief](Flipkart_results.html) is a standalone HTML summary. Open it locally in a browser.

## Results

The analysis covers 85,907 rated interactions from August 2023. Logistic regression performed best on validation against categorical naive Bayes. On the final-week test set of 20,705 cases, the model's top 10% contained 566 low ratings among 2,070 flagged cases.

| Held-out measure | Result |
| --- | ---: |
| Precision at 10% capacity | 27.3% |
| Expected precision from random selection | 12.7% |
| Recall at 10% capacity | 21.5% |
| Average precision | 0.233 |
| Constant-baseline average precision | 0.127 |

Response delay and issue type contributed most to ranking performance. Start process reviews with Returns and Order Related cases. Use a randomized pilot to evaluate outreach against usual handling. Validate on newer data and monitor survey participation because the analysis covers one month of survey respondents.

## Reproduce

1. Obtain the original project file, `Customer_support_data.csv`, from the course materials or another authorized copy. The repository contains aggregate outputs. Keep the source data local.
2. Place the CSV next to the notebook or set the `FLIPKART_CSV` environment variable to its path.
3. Open `Flipkart_CSAT.ipynb` in Jupyter or Google Colab and run all cells with Python 3. The analysis code uses the Python standard library.

The workbook-style notebook follows the sample ML submission's analytical sequence. The evaluation uses chronological training, validation and test periods. Survey content and identifiers stay out of the model inputs. The 10% queue size is an illustrative workload assumption.

