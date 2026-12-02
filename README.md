Telecom Customer Churn Prediction System

Manav Rachna International Institute of Research and Studies School of Computer Application | MCA-B, 3rd Semester | Course Code: 6.5CA100C01H

Submitted by: Aman Kumar Akhil (Roll No: 25/SCA/MCAN/059)
Submitted to: Dr. Priyanka Dadhich

Overview

Customer churn occurs when a customer stops using a company's services. This project applies data mining classification techniques in WEKA to the IBM Telco Customer Churn dataset (7,043 records, 21 original attributes) to predict whether a customer is likely to churn.

Three classifiers were evaluated using stratified 10-fold cross-validation:

J48 Decision Tree
Naive Bayes
Random Forest

Key finding: Random Forest has the highest accuracy (78.69%), while Naive Bayes has the highest churn recall (80.1%). Model choice should depend on the project objective, not accuracy alone.

Repository Structure
├── Dataset/        # Telecom-Customer-Churn.csv and Processed Data.arff
├── Report/         # Project-Report.docx and Project-Report.pdf
├── Screenshots/    # WEKA Explorer screenshots
├── .gitignore
└── README.md
Dataset
Source: IBM Telco Customer Churn
Records: 7,043
Target: Churn (No / Yes)
Attribute	Meaning
customerID	Unique identifier (removed before modelling)
gender	Customer gender
SeniorCitizen	Whether the customer is a senior citizen
Partner / Dependents	Household information
tenure	Months the customer has stayed with the company
Contract	Month-to-month, one year or two year
MonthlyCharges	Monthly charges
TotalCharges	Total charges recorded
Churn	Whether the customer left
Methodology
Load dataset in WEKA Explorer
Remove customerID
Apply ReplaceMissingValues (11 missing TotalCharges values)
Set Churn as class attribute and explore attributes
Train J48, Naive Bayes and Random Forest with 10-fold cross-validation
Compare results
WEKA Settings
Task	WEKA scheme
Missing values	weka.filters.unsupervised.attribute.ReplaceMissingValues
J48	weka.classifiers.trees.J48 -C 0.25 -M 2
Naive Bayes	weka.classifiers.bayes.NaiveBayes
Random Forest	weka.classifiers.trees.RandomForest -P 100 -I 100 -num-slots 1 -K 0 -M 1.0 -V 0.001 -S 1
Exploratory Analysis

Churn distribution (imbalanced, so class-wise metrics are reported)

Class	Customers	Percentage
No	5,174	73.46%
Yes	1,869	26.54%

Contract type

Contract	Customers	Percentage
Month-to-month	3,875	55.02%
One year	1,473	20.91%
Two year	1,695	24.07%
Churn is proportionally higher in month-to-month contracts (an association, not proof of causation).
Churn is more common among customers with shorter tenure.
Tenure: min 0, max 72, mean 32.371 months. Monthly charges: min 18.25, max 118.75, mean 64.762.
Results

Precision, recall and F-measure refer to the class Churn = Yes.

Metric	J48	Naive Bayes	Random Forest
Correctly classified	5,493	5,115	5,542
Incorrectly classified	1,550	1,928	1,501
Accuracy	77.99%	72.63%	78.69%
Churn precision	60.6%	49.0%	62.8%
Churn recall	49.0%	80.1%	48.4%
Churn F-measure	54.1%	60.8%	54.7%
ROC area	0.758	0.819	0.820
Confusion Matrices

J48

Actual \ Predicted	No	Yes
No	4,578	596
Yes	954	915

Naive Bayes

Actual \ Predicted	No	Yes
No	3,618	1,556
Yes	372	1,497

Random Forest

Actual \ Predicted	No	Yes
No	4,637	537
Yes	964	905
Conclusion

No single model is best for every objective. Random Forest is strongest on accuracy and ROC area, while Naive Bayes is strongest on churn recall and F-measure, at the cost of 1,556 false positives. A real deployment would need further validation, an assessment of false positive and false negative costs, and possibly threshold tuning.

Requirements
Software: WEKA Explorer, on Windows / macOS / Linux
Hardware: Intel Core i3 / Ryzen 3 or higher, 4 GB RAM minimum (8 GB recommended), 1 GB free storage
How to Run
Open WEKA Explorer
Preprocess tab, then Open file and select Dataset/Telecom-Customer-Churn.csv (or Dataset/Processed Data.arff to skip preprocessing)
Classify tab, choose a classifier, select 10-fold cross-validation, then Start
