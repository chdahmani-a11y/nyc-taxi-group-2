\# NYC Taxi Big Data Analysis - Group 2



\## Project Overview



This project focuses on analyzing New York City Yellow Taxi trip data using Big Data technologies, mainly Apache Spark and PySpark.



The objective is to process a large-scale dataset and apply Big Data techniques including data loading, cleaning, transformation, filtering, sorting, and aggregation to extract meaningful insights about taxi trips, revenues, payment methods, and trip patterns.



The project uses NYC Yellow Taxi data from:



\- January 2024

\- February 2024

\- March 2024



\---



\# Technologies Used



\- Python

\- Apache Spark

\- PySpark

\- Jupyter Notebook

\- Parquet files

\- Git and GitHub



\---



\# Dataset Description



The project uses NYC Yellow Taxi trip records.



Initial datasets:



| Month | Number of trips |

|------|----------------:|

| January 2024 | 2,964,624 |

| February 2024 | 3,007,526 |

| March 2024 | 3,582,628 |



After combining the three datasets:



\*\*Total initial records: 9,554,778 trips\*\*



\---



\# Task 1 - Data Loading and Cleaning



\## Data Loading



The three monthly Parquet files were loaded using PySpark and combined into one DataFrame.



The dataset schema was analyzed to identify:



\- Trip timestamps

\- Trip distance

\- Pickup and dropoff locations

\- Payment information

\- Fare details



\---



\## Data Cleaning



Invalid records were removed using the following conditions:



\- trip\_distance <= 0

\- fare\_amount <= 0

\- total\_amount <= 0

\- Dropoff datetime before pickup datetime



Cleaning results:



| Step | Number of records |

|------|------------------:|

| Initial dataset | 9,554,778 |

| Invalid trips removed | 343,870 |

| Final cleaned dataset | 9,210,908 |



Approximately 3.6% of the data was removed during the cleaning process.



\---



\## Feature Engineering



New features were created to support analysis:



\- trip\_duration\_min : duration of the trip in minutes

\- pickup\_hour : pickup hour

\- pickup\_day : day of the week

\- pickup\_month : month



\---

| Question | Answer |
|----------|--------|
| Rows before cleaning | **9,554,778** |
| Rows after cleaning | **9,210,908** |

\# Task 2 - Data Selection, Filtering and Sorting



\## Data Selection



Important columns were selected:



\- tpep\_pickup\_datetime

\- tpep\_dropoff\_datetime

\- PULocationID

\- DOLocationID

\- trip\_distance

\- trip\_duration\_min

\- total\_amount

\- payment\_type



\---



\## Data Filtering



\### Long Trips



Condition:



trip\_distance > 10 miles



Result:



\*\*703,451 trips\*\*



Approximately 7.6% of the cleaned dataset.



\---



\### High Revenue Trips



Condition:



total\_amount > 100$



Result:



\*\*117,673 trips\*\*



Approximately 1.28% of the cleaned dataset.



\---



\## Data Sorting



Trips were sorted by:



total\_amount descending



to identify the highest revenue trips.



Some extreme values were detected as possible outliers.



\---

| trip_distance | fare_amount | total_amount | passenger_count | payment_type |
|---|---|---|---|---|
|99.77|260.00|291.38|1|2|
|99.58|340.00|369.69|1|1|
|99.04|450.00|483.01|1|1|
|99.00|591.70|623.71|2|2|
|97.91|585.40|606.03|4|2|
|97.78|530.00|544.38|1|2|
|97.53|228.30|262.68|NULL|0|
|97.50|353.70|450.20|1|3|
|97.30|400.00|498.26|1|1|
|97.22|586.10|610.67|1|2|

| Question | Answer |
|---|---:|
| Trips with more than 4 passengers | 162,716 |
| Trips paid in cash (`payment_type` = 2) | 1,277,045 |
| Trips with a tip of more than 20 dollars | 52,794 |






\# Task 3 - GroupBy and Aggregation



Several aggregation analyses were performed using PySpark.



\---



\## Payment Analysis



The dataset was grouped by payment\_type.



Main observation:



Payment type 1 is the dominant payment method.



Results:



\- Number of trips: 7,196,329

\- Approximately 78% of all trips



The analysis also calculated average amount and total revenue for each payment type.



\---



\## Pickup Zone Analysis



Trips were grouped by:



PULocationID



to identify the most active pickup zones.



The following metrics were calculated:



\- Number of trips per zone

\- Total revenue per zone



The most active pickup zone was:



PULocationID = 161



with:



442,026 trips



\---



\## Hourly Analysis



Trips were analyzed according to pickup hour.



The busiest hours were:



| Hour | Number of trips |

|------|----------------:|

| 18:00 | 666,969 |

| 17:00 | 632,738 |

| 19:00 | 591,932 |



The highest taxi activity occurs during the evening peak period.



\---



\# Conclusion



Using PySpark, more than 9 million NYC taxi trips were successfully processed and analyzed.



The completed tasks include:



\- Data loading

\- Data cleaning

\- Feature engineering

\- Data selection

\- Data filtering

\- Data sorting

\- GroupBy aggregation analysis



The remaining tasks will be completed by other members of Group 2.



\---

| Payment Type | Trips | Average Fare | Average Tip |
|-------------:|------:|-------------:|------------:|
|0|628,996|19.64|1.07|
|1|7,196,270|18.63|4.20|
|2|1,277,045|18.68|1.94|
|3|33,769|17.75|0.01|
|4|74,587|20.29|0.02|


| Pickup Day | Trips | Average Duration (minutes) |
|------------:|------:|---------------------------:|
|1|1,168,081|15.29|
|2|1,093,406|16.20|
|3|1,255,302|16.36|
|4|1,381,675|16.76|
|5|1,491,462|17.16|
|6|1,386,035|16.56|
|7|1,434,706|15.38|

Question
Why is the average tip of cash trips close to 0?

Answer

Most cash tips are not recorded electronically because they are given directly to the driver. As a result, the dataset records very low tip amounts for cash payments, while tips paid by credit card are automatically stored.



\# Team



NYC Taxi Big Data Project - Group 2



Members will continue the remaining tasks and complete the final project.

