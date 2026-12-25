# QuickCart Stockout Risk Prediction

## Project Overview
QuickCart Stockout Risk Prediction is a Machine Learning project that predicts the risk of inventory stockouts for different products across multiple stores.

The project classifies inventory conditions into three categories:
- **Safe**
- **At-Risk**
- **Imminent**

The objective is to help warehouse and inventory managers identify products that may run out of stock and take preventive action.

## Project Objectives
- Analyze daily inventory data.
- Identify factors affecting stockout risk.
- Perform data cleaning and exploratory data analysis.
- Engineer useful features for prediction.
- Train and compare Machine Learning classification models.
- Evaluate models using classification metrics.
- Identify the most suitable model for stockout risk detection.

## Dataset Description
The dataset contains:
- 12 stores
- 60 SKUs
- 15 suppliers
- 30 days of inventory records
- 21,600 daily inventory records

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Machine Learning Models
1. Dummy Classifier (Baseline)
2. Logistic Regression
3. Random Forest Classifier

## Model Performance

| Model | Accuracy |
|---|---:|
| Dummy Classifier | 62.28% |
| Logistic Regression | 90.71% |
| Random Forest | 92.36% |

Logistic Regression achieved higher Imminent-class recall (89.55%) than Random Forest (61.55%). It was selected as the preferred model because detecting imminent stockouts is especially important for this project.

## Project Workflow
1. Data collection and loading
2. Data understanding
3. Data cleaning
4. Data merging
5. Exploratory Data Analysis
6. Feature engineering
7. Data preprocessing
8. Model training
9. Model evaluation
10. Model selection
11. Business insights and conclusion

## Repository Structure
- `QuickCart_Stockout_Risk_Project.ipynb` – Project implementation and analysis.
- `QuickCart_Project_Report.pdf` – Detailed project report.
- `data/` – Processed dataset, if included.
- `models/` – Trained model, if included.
- `results/` – Evaluation results and graphs.

## Conclusion
The project demonstrates how Machine Learning can support inventory management by identifying products at risk of stockouts. The predictions can help businesses plan replenishment and reduce inventory shortages.

## Author
[Your Name]

## Note
Model performance is based on the project dataset and evaluation split. Further validation is required before real-world deployment.
