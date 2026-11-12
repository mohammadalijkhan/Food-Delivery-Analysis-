# Food-Delivery-Analysis-
# Food Delivery Time Analysis and Anomaly Detection Using Machine Learning

## 1. Project overview

The objective of this project is to analyse food delivery times, understand their distribution, identify unusually long delivery durations (spikes), and compare statistical and machine learning techniques for detecting delivery-time anomalies.

The project uses a dataset containing 11,399 food delivery records, with two primary columns: Order ID and Time Taken (minutes).

## 2.  Implemented in the project

### 1. Data collection and preprocessing

- Imported the food delivery dataset using Python and Pandas.
- Examined the dataset structure, columns and data types.
- Checked for missing values and duplicate records.
- Prepared the delivery-time column for analysis.

### 2. Exploratory Data Analysis (EDA)

Performed statistical and visual analysis to understand delivery-time behaviour.

 Analysed:

- Mean and median delivery time.
- Minimum and maximum delivery time.
- Standard deviation.
- Delivery-time distribution.
- Histogram and boxplot visualizations.

Key finding: The average delivery time is approximately 26.23 minutes, while the maximum recorded delivery time is approximately 52.32 minutes.

### 3. IQR (Interquartile Range) – Statistical Anomaly Detection

Used the IQR method to identify unusually long delivery times.

The method calculates the upper threshold using:

\\[ Upper=Q3+1.5(IQR) \\]

Results:

- Upper threshold: 50.13 minutes.
- Detected extreme delivery records: 18.

This identifies deliveries that are statistically much longer than the normal distribution.

### 4. Isolation Forest – Machine Learning Anomaly Detection

Implemented the Isolation Forest algorithm to identify unusual delivery durations.

Unlike the IQR method, Isolation Forest identifies observations that deviate from the overall data distribution, including unusually short and unusually long deliveries.

 Sparated the long-duration anomalies for your delivery-delay analysis.

Result: 426 unusually long delivery observations were identified in your experiment.

### 5. Comparison of both algorithms

Compared the outputs of IQR and Isolation Forest to understand their detection behaviour.

| Parameter               | IQR   | Isolation Forest |
| ----------------------- | ----- | ---------------- |
| Detected long anomalies | 18    | 426              |
| Detection percentage    | 0.16% | 3.74%            |
| Common anomalies        | 18    | 18               |

This comparison shows that Isolation Forest identifies a wider range of unusual delivery durations, while IQR focuses on extreme statistical outliers.

## 3. Technologies and libraries used

| Technology       | Purpose                         |
| ---------------- | ------------------------------- |
| Python           | Programming language            |
| Pandas           | Data manipulation               |
| NumPy            | Numerical calculations          |
| Matplotlib       | Data visualization              |
| Seaborn          | Statistical visualization       |
| Scikit-learn     | Isolation Forest implementation |
| Jupyter Notebook | Development environment         |

## 4. Final outcome of the project

 Project successfully demonstrates:

1. Statistical analysis of food delivery durations.
2. Identification of delivery-time patterns.
3. Detection of extreme delivery-time spikes using IQR.
4. Machine learning-based anomaly detection using Isolation Forest.
5. Comparison of statistical and machine learning anomaly-detection techniques.

## 5. Limitations

The dataset contains only Order ID and delivery time. Therefore, the project cannot establish the actual reasons behind delivery delays.

Factors such as traffic, weather, delivery distance, restaurant preparation time and delivery-person performance would be required for proper root-cause analysis.

## 6. Conclusion

The project demonstrates how statistical techniques and unsupervised machine learning can be applied to food delivery data to identify unusual delivery durations. By comparing IQR and Isolation Forest, the analysis highlights the difference between extreme statistical outliers and a broader set of unusual observations.

The findings can serve as a foundation for more advanced delivery-delay prediction and operational analysis when additional real-world delivery information becomes available.

In simple words, what did you build?

You built a Python-based food delivery analysis system that studies delivery-time patterns and uses two different approaches — IQR and Isolation Forest — to identify unusually long deliveries and compare their results.

This is your actual project's scope. You have performed anomaly detection, not yet built a delivery-time prediction or root-cause identification system.
