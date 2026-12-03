# Food Delivery Data Analysis

## Kagnus Internship Project

This project focuses on analyzing a food delivery dataset to understand delivery performance, investigate data quality, and explore operational factors associated with delivery duration.

The project is organized into four weekly milestones, with each stage building on the previous one. It emphasizes data accuracy, transparent analytical decisions, reproducibility, and clear communication of findings.

## Project Objectives

- Understand the dataset structure, variables, and data quality.
- Prepare a reliable dataset while preserving the original data.
- Explore delivery duration and its relationship with operational factors.
- Identify meaningful patterns and potential areas for further investigation.
- Communicate findings through data visualizations and evidence-based recommendations.

## Dataset Overview

The project uses the food delivery dataset provided through the Kagnus internship.

The dataset contains **45,584 records and 20 columns**, covering delivery information such as:

- Delivery person characteristics and ratings.
- Restaurant and delivery location coordinates.
- Order and pickup times.
- Weather and road traffic conditions.
- Vehicle type and condition.
- Multiple deliveries and festival indicators.
- Total delivery duration.

The target variable for the exploratory analysis is `Time_taken (min)`, which represents the recorded delivery duration in minutes.

The original dataset is preserved. The cleaned version is stored separately in `data/processed/`.

## Tools and Technologies

- **Python** – Main programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Jupyter Notebook / Google Colab** – Development environment.
- **Git and GitHub** – Version control and project documentation.

## Project Structure

```text
food-delivery-data-analysis/
│
├── data/
│   ├── raw/
│   │   └── README.md
│   └── processed/
│       └── cleaned_food_delivery.csv
│
├── notebooks/
│   ├── 01_data_understanding_and_cleaning.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_visualization.ipynb
│   └── 04_final_analysis.ipynb
│
├── visualizations/
│   ├── initial_distance_vs_duration.png
│   ├── 01_delivery_duration_distribution.png
│   ├── 02_traffic_comparison.png
│   ├── 03_weather_comparison.png
│   ├── 04_distance_vs_duration.png
│   └── 05_vehicle_comparison.png
│
├── docs/
│   └── cleaning_log.csv
│
├── README.md
└── requirements.txt
```

## Weekly Progress

### Week 1 — Dataset Understanding and Cleaning

**Objective:** Understand the dataset, identify data quality issues, and prepare a separate cleaned dataset for subsequent analysis.

**Work completed:**

- Inspected the dataset structure, columns, data types, and descriptive statistics.
- Investigated missing values, duplicate records, inconsistent categories, and unusual numerical values.
- Examined potential anomalies in coordinate and rating fields.
- Applied only justified cleaning operations and documented relevant decisions in a cleaning log.
- Preserved the original dataset and exported the processed version.

**Key data quality observations:**

- Missing values were identified across several columns, including delivery person age, ratings, order time, weather, traffic density, and city.
- No duplicate IDs or fully duplicated records were identified.
- Fifty-three delivery ratings had a value of 6, outside the expected 1–5 scale. These values were investigated rather than automatically removed.
- Unusual coordinate values and category variations were documented without making unsupported assumptions.

**Output:** `notebooks/01_data_understanding_and_cleaning.ipynb`

### Week 2 — Exploratory Data Analysis (EDA)

**Objective:** Explore delivery duration and investigate its relationship with selected operational factors.

**Work completed:**

- Calculated descriptive statistics to establish a baseline for delivery duration.
- Examined the delivery-time distribution using histograms and boxplots.
- Compared delivery duration across traffic, weather, vehicle type, and multiple-delivery categories.
- Grouped delivery ratings into broader categories to make comparisons easier to interpret.
- Investigated the relationship between geographical distance and delivery duration using the Haversine formula, correlation analysis, and an initial scatter plot.
- Compared alternative coordinate-filtering scenarios to understand how coordinate assumptions influence the distance analysis.
- Conducted a sensitivity comparison to evaluate the effect of excluding the 53 rating values of 6.

**Initial delivery-duration baseline:**

| Metric | Result |
|---|---:|
| Number of records | 45,584 |
| Mean | 26.29 minutes |
| Median | 26 minutes |
| Minimum | 10 minutes |
| Maximum | 54 minutes |
| Standard deviation | 9.38 minutes |
| First quartile (Q1) | 19 minutes |
| Third quartile (Q3) | 32 minutes |

**Selected preliminary observations:**

- Orders in the `Jam` traffic category had the highest average delivery duration (31.18 minutes), while `Low` traffic had the lowest (21.27 minutes).
- Cloudy and foggy weather categories had the highest average delivery durations, at approximately 28.9 minutes.
- Motorcycle deliveries had an average duration of 27.61 minutes, compared with approximately 24.5 minutes for scooter and electric scooter deliveries.
- Delivery duration increased across the multiple-delivery categories: the average ranged from 22.88 minutes for zero multiple deliveries to 47.82 minutes for three.
- The rating-group comparison showed longer average delivery durations in the lower-rating group than in the higher-rating group. This is an association, not evidence of causation.

These observations are exploratory and should be interpreted alongside group sizes, missing values, and the limitations of the dataset.

**Output:** `notebooks/02_exploratory_data_analysis.ipynb`

**Initial distance visualization:** `visualizations/initial_distance_vs_duration.png`

### Week 3 — Visualization and Interpretation

**Objective:** Transform the findings from Week 2 into clear and meaningful visualizations to communicate delivery-duration patterns and differences across operational factors.

Five visualizations were created using Matplotlib and Pandas, based on the cleaned dataset and calculations performed during the previous weeks.

**Visualizations created:**

**1. Delivery Duration Distribution — Histogram**

File: [`01_delivery_duration_distribution.png`](https://github.com/belguerouidouaa-db/food-delivery-data-analysis/blob/main/visualizations/01_delivery_duration_distribution.png)

- Displays the distribution of delivery durations across the dataset.
- Most delivery durations are concentrated approximately between 19 and 30 minutes.
- The distribution is positively (right) skewed, with fewer deliveries taking considerably longer.

**2. Traffic Comparison — Bar Chart**

File: [`02_traffic_comparison.png`](https://github.com/belguerouidouaa-db/food-delivery-data-analysis/blob/main/visualizations/02_traffic_comparison.png)

- Compares median delivery duration across traffic categories.
- Jam traffic has the highest median delivery duration (31 minutes), while Low traffic has the lowest (20 minutes).
- High and Medium traffic categories have similar median durations of approximately 27 minutes.

**3. Weather Comparison — Bar Chart**

File: [`03_weather_comparison.png`](https://github.com/belguerouidouaa-db/food-delivery-data-analysis/blob/main/visualizations/03_weather_comparison.png)

- Compares average delivery duration across weather conditions.
- Cloudy and Fog conditions show the highest average delivery durations, at approximately 28.9 minutes.
- Sunny conditions show the lowest average duration, at approximately 21.9 minutes.

**4. Distance vs. Delivery Duration — Scatter Plot**

File: [`04_distance_vs_duration.png`](https://github.com/belguerouidouaa-db/food-delivery-data-analysis/blob/main/visualizations/04_distance_vs_duration.png)

- Examines the relationship between calculated delivery distance and delivery duration.
- The Pearson correlation coefficient is approximately 0.3205, indicating a positive association between distance and delivery duration.
- Scenario B was used for coordinate handling: suspicious delivery-coordinate pairs and zero restaurant coordinates were excluded, while negative restaurant coordinates were converted to absolute values. This assumption was retained as a sensitivity-analysis approach rather than a verified geographical correction.

**5. Vehicle Comparison — Box Plot**

File: [`05_vehicle_comparison.png`](https://github.com/belguerouidouaa-db/food-delivery-data-analysis/blob/main/visualizations/05_vehicle_comparison.png)

- Compares delivery-duration distributions across vehicle categories using medians, interquartile ranges, whiskers, and outliers.
- Motorcycles and bicycles have median delivery durations of approximately 26 minutes, while scooters and electric scooters have medians of approximately 24 minutes.
- The bicycle category contains only 68 deliveries, compared with 26,429 motorcycle deliveries, so comparisons involving bicycles should be interpreted cautiously.

**Tools and techniques used:**

- **Pandas:** Data preparation, grouping, and aggregation.
- **NumPy:** Numerical calculations.
- **Matplotlib:** Creating and customizing visualizations.
- **Python:** Data manipulation, functions, and loops.

**Key notes and limitations:**

- All visualizations were generated using the cleaned dataset from Week 1 and the analytical findings from Week 2.
- The original Week 1 and Week 2 notebooks were preserved.
- Observed differences and relationships do not establish causation.
- Some categories have considerably smaller sample sizes than others.
- Distance results depend on the coordinate-handling assumptions used in Scenario B.

**Deliverables:**

- `notebooks/03_visualization.ipynb`
- Five exported PNG visualizations in the `visualizations/` folder.
- Written interpretations and limitations for each chart.

**Status:** Week 3 visualization and interpretation completed.

### Week 4 — Final Analysis and Reporting

**Objective:** Consolidate the results from the previous weeks, identify the most important operational findings, develop evidence-based recommendations, and present the project's conclusions and limitations.

The final analysis brought together the data quality observations, exploratory analysis, and visualizations to identify patterns associated with delivery duration.

#### Key Findings

**Finding 1 — Distribution of Delivery Duration**

- Delivery durations ranged from 10 to 54 minutes.
- Most deliveries were concentrated approximately between 19 and 32 minutes.
- The distribution was positively (right) skewed, indicating that fewer deliveries took considerably longer than the majority.

**Finding 2 — Potential Outliers in Delivery Duration**

- The interquartile range (IQR) was 13 minutes.
- The upper outlier fence was 51.5 minutes.
- A total of 270 observations (approximately 0.59% of the dataset) were identified above the upper fence.
- These observations were retained because they may represent genuine longer deliveries rather than data-entry errors.

**Finding 3 — Relationship Between Traffic Density and Delivery Duration**

| Traffic Category | Number of Records | Mean Duration | Median Duration |
|---|---:|---:|---:|
| Jam | 14,139 | 31.18 min | 31 min |
| High | 4,423 | 27.24 min | 27 min |
| Medium | 10,945 | 26.70 min | 27 min |
| Low | 15,476 | 21.27 min | 20 min |

- The Jam category had the highest average and median delivery durations.
- The median delivery duration under Jam traffic was 11 minutes higher than under Low traffic.
- This suggests a strong association between traffic density and delivery duration.

**Finding 4 — Relationship Between Weather Conditions and Delivery Duration**

| Weather Condition | Number of Records | Mean Duration | Median Duration |
|---|---:|---:|---:|
| Cloudy | 7,533 | 28.92 min | 28 min |
| Fog | 7,653 | 28.91 min | 28 min |
| Windy | 7,422 | 26.12 min | 26 min |
| Sandstorms | 7,494 | 25.88 min | 26 min |
| Stormy | 7,584 | 25.87 min | 26 min |
| Sunny | 7,282 | 21.86 min | 20 min |

- Cloudy and Fog conditions had the highest average delivery durations.
- Their median delivery duration was 8 minutes higher than that of Sunny conditions.
- Weather conditions may be associated with differences in delivery performance.

**Finding 5 — Delivery Duration Across Vehicle Types**

| Vehicle Type | Number of Records | Mean Duration | Median Duration |
|---|---:|---:|---:|
| Motorcycle | 26,429 | 27.61 min | 26 min |
| Bicycle | 68 | 26.43 min | 26 min |
| Scooter | 15,273 | 24.48 min | 24 min |
| Electric scooter | 3,814 | 24.47 min | 24 min |

- Motorcycle deliveries had a higher average duration than scooter and electric scooter deliveries.
- Scooter and electric scooter averages were very similar.
- The vehicle categories have considerably different sample sizes, particularly the bicycle category. Therefore, these differences should not be interpreted as proof that one vehicle type is more efficient than another.

**Finding 6 — Relationship Between Multiple-Delivery Values and Delivery Duration**

| `multiple_deliveries` Value | Number of Records | Mean Duration | Median Duration |
|---|---:|---:|---:|
| 0 | 14,094 | 22.88 min | 22 min |
| 1 | 28,151 | 26.85 min | 26 min |
| 2 | 1,985 | 40.45 min | 40 min |
| 3 | 361 | 47.82 min | 48 min |

- Delivery duration increased across the recorded values in the `multiple_deliveries` column.
- The median duration for value 3 was 26 minutes higher than for value 0.
- Values 2 and 3 together represented 2,346 records, approximately 5.1% of the dataset.
- The exact meaning of these values was not documented, so their operational interpretation requires further clarification.

**Finding 7 — Relationship Between Customer Ratings and Delivery Duration**

| Rating Group | Number of Records | Mean Duration | Median Duration |
|---|---:|---:|---:|
| Lower | 1,367 | 36.83 min | 36 min |
| Middle | 6,694 | 34.65 min | 34 min |
| High | 35,562 | 24.31 min | 24 min |

- The lower-rating group had the highest average and median delivery durations.
- Its median delivery duration was 12 minutes higher than that of the high-rating group.
- The rating-group comparison suggests an association between longer delivery durations and lower customer ratings.
- However, this relationship does not establish that delivery duration directly causes lower ratings.

A total of 43,623 records were assigned to the three rating groups. The remaining 1,961 records were not included because their ratings were missing or invalid.

#### Operational Recommendations

Based on the findings, three recommendations were proposed for further investigation.

**Recommendation 1 — Improving Delivery Efficiency Through Operational Planning**

**Observed pattern:**
Traffic density, weather conditions, and the recorded values in `multiple_deliveries` were associated with differences in delivery duration.

**Evidence:**
- Jam traffic had a median delivery duration of 31 minutes, compared with 20 minutes under Low traffic.
- Cloudy and Fog conditions had median durations of 28 minutes, compared with 20 minutes under Sunny conditions.
- The median duration increased from 22 minutes for `multiple_deliveries` value 0 to 48 minutes for value 3.

**Proposed actions:**
- Investigate alternative routes and delivery planning strategies during periods of high traffic.
- Consider weather conditions when planning delivery schedules and prioritizing driver safety.
- Review delivery grouping and assignment procedures to understand their relationship with longer delivery durations.
- Evaluate driver availability and fleet capacity during periods of high demand.

**Operational area:** Route planning, delivery scheduling, and dispatch management.

**Further validation required:** Clarify the meaning of `multiple_deliveries` values and obtain additional information about routes, driver availability, fleet capacity, and delivery assignment procedures.

**Recommendation 2 — Improving Customer Satisfaction Through Delivery Performance**

**Observed pattern:**
Lower customer-rating groups were associated with longer delivery durations.

**Evidence:**
- The lower-rating group had a median delivery duration of 36 minutes.
- The high-rating group had a median delivery duration of 24 minutes.
- This represents a 12-minute difference between the two groups.

**Proposed actions:**
- Investigate operational factors associated with longer delivery durations.
- Review customer feedback to identify other possible sources of dissatisfaction.
- Evaluate delivery assignment, route planning, and driver availability to identify potential areas for improvement.

**Operational area:** Customer experience and delivery performance management.

**Further validation required:** Additional customer feedback and operational data are needed to understand the relationship between delivery duration and customer ratings. The observed association does not establish causation.

**Recommendation 3 — Evaluating Vehicle Allocation and Fleet Planning**

**Observed pattern:**
Scooter and electric scooter deliveries had lower average delivery durations than motorcycle deliveries.

**Evidence:**
- Motorcycle average duration: 27.61 minutes.
- Scooter average duration: 24.48 minutes.
- Electric scooter average duration: 24.47 minutes.

**Proposed actions:**
- Investigate whether alternative vehicle types could be suitable for certain delivery conditions.
- Evaluate vehicle allocation based on operational requirements and delivery characteristics.
- Consider vehicle availability, maintenance, and operating costs before making fleet-related decisions.

**Operational area:** Fleet management and vehicle allocation.

**Further validation required:** Comparisons should be conducted using more representative samples while accounting for delivery distance, traffic conditions, weather, vehicle availability, and operating costs.

#### Conclusion

Throughout this four-week journey, divided into four deliverables, we went through multiple phases that progressively contributed to building a complete data analysis project for a food delivery company.

We started with data cleaning as the first step to improve the quality and consistency of our future analysis. Although no duplicated records were found, we identified missing values, unusual values, and potential inconsistencies. Most of these observations were flagged and retained due to the lack of sufficient documentation or a data dictionary to confirm whether they were actual errors.

We then moved on to Exploratory Data Analysis (EDA), focusing mainly on our target variable, delivery duration. Through this analysis, we identified several factors associated with delivery duration, particularly traffic density, weather conditions, and the recorded values in the `multiple_deliveries` column. We also explored the relationship between delivery duration, vehicle type, and customer ratings.

After that, we moved to the data visualization phase, where we used different charts to visually represent and further examine the patterns discovered during EDA. These visualizations helped us confirm and communicate our previous observations more clearly, making it easier to identify distributions, compare categories, and understand relationships between variables.

Based on these findings, we proposed three operational recommendations focusing on improving delivery efficiency, investigating ways to enhance customer satisfaction, and evaluating vehicle allocation and fleet planning.

However, these recommendations require further investigation, better documentation, and additional information before any operational decisions can be made. Despite the limitations of the available dataset, this project provided useful insights into food delivery operations and identified several patterns worth exploring further.

Ultimately, our main objective was to identify opportunities to reduce delivery durations and potentially improve customer satisfaction, contributing to better service quality and more efficient operations in the future.

## Assumptions, Limitations and Future Work

Several limitations were encountered throughout the project and should be considered when interpreting the results.

**1. Lack of an Official Data Dictionary**

- The dataset did not include an official data dictionary explaining all variables and their possible values.
- The exact meaning of the `multiple_deliveries` values (0–3) and `Vehicle_condition` values (0–3) could not be confirmed.
- Unusual values, such as age values of 15 and rating values of 6, were flagged rather than automatically modified or deleted.

**2. Missing Values and Unusual Observations**

- Missing values were retained where their removal or imputation could not be justified.
- Potential outliers in delivery duration were identified but not removed.
- The rating-group analysis excluded missing and invalid ratings, which reduced the number of records included in that comparison.
- Dates without recorded orders cannot automatically be interpreted as days when no deliveries took place.

**3. Geographical and Time-Related Limitations**

- Some restaurant coordinates contained zero or unusual values, which were flagged during data cleaning.
- Certain delivery coordinate pairs were considered suspicious and excluded from the distance analysis.
- Converting negative restaurant coordinates into absolute values in Scenario B was an analytical assumption, not a verified geographical correction.
- Some time values were recorded in decimal formats and were not converted without sufficient documentation.
- The dataset did not provide additional route information that could explain the actual paths taken by delivery drivers.

**4. Unequal Sample Sizes**

- Some categories contained considerably fewer observations than others.
- For example, the bicycle category contained only 68 records, compared with 26,429 motorcycle records.
- Comparisons between categories with very different sample sizes should therefore be interpreted cautiously.

**5. Analytical Limitations**

- The analysis mainly focused on grouped comparisons, descriptive statistics, and correlation.
- Observed relationships do not establish causal relationships.
- Other factors that may influence delivery duration, such as driver experience, route selection, delivery assignment procedures, and fleet availability, were not fully available in the dataset.

**Future Work**

Further analysis could be improved by:

- Obtaining an official data dictionary and clarifying undocumented variable meanings.
- Consulting stakeholders to validate unusual values and coordinate assumptions.
- Including geographical route information and more detailed traffic data.
- Collecting information about driver experience, availability, and fleet capacity.
- Investigating operating costs and vehicle characteristics.
- Incorporating more detailed customer feedback to better understand satisfaction.

These improvements would allow more reliable comparisons and support stronger operational recommendations.

## Running the Project

1. Clone or download this repository.
2. Install the required Python packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Ensure that the cleaned dataset is available at:

   `data/processed/cleaned_food_delivery.csv`

4. Open the required notebook using Jupyter Notebook, JupyterLab, or Google Colab.
5. Execute the notebook cells in order.

The original dataset is not included in the repository unless redistribution is permitted. Refer to `data/raw/README.md` for its source and access information.

## Repository

[Food Delivery Data Analysis — GitHub](https://github.com/belguerouidouaa-db/food-delivery-data-analysis)

