# NYC Taxi Trip Time · Proj 2




### Phase A: main findings (Tasks 1-3)

#### Task 1 · Load and clean

| Question | Answer |
|---|---|
| Rows before cleaning | 9,554,778 |
| Rows after cleaning | 9,297,422 |

The cleaning keeps the trips with a pickup date from January to March 2024, a duration of more than 1 minute and at most 180 minutes, and a distance of more than 0 and at most 100 miles. It removes 257,356 rows (about 2.7 %).

#### Task 2 · Select, filter and sort

The 10 longest trips by distance:

| tpep_pickup_datetime | PULocationID | DOLocationID | trip_distance | duration_min | total_amount |
|---|---|---|---|---|---|
| 2024-03-12 06:41:35 | 48 | 265 | 99.77 | 110.82 | 291.38 |
| 2024-03-06 11:22:01 | 132 | 265 | 99.58 | 117.17 | 369.69 |
| 2024-02-10 20:31:44 | 132 | 265 | 99.04 | 114.83 | 483.01 |
| 2024-01-27 15:42:54 | 132 | 265 | 99.00 | 105.47 | 623.71 |
| 2024-01-17 17:14:51 | 132 | 265 | 97.91 | 144.17 | 606.03 |
| 2024-03-26 00:09:42 | 148 | 265 | 97.78 | 104.33 | 544.38 |
| 2024-03-16 06:15:00 | 170 | 265 | 97.53 | 97.00 | 262.68 |
| 2024-01-18 11:45:51 | 264 | 265 | 97.50 | 121.82 | 450.20 |
| 2024-02-05 11:53:41 | 216 | 265 | 97.30 | 97.98 | 498.26 |
| 2024-01-17 00:54:07 | 132 | 265 | 97.22 | 99.22 | 610.67 |

All the 10 trips end in zone 265 and most of them start in zone 132. Their duration is between 97 and 144 minutes.

| Question | Answer |
|---|---|
| Trips with more than 4 passengers | 161,896 |
| Trips paid in cash (`payment_type = 2`) | 1,290,761 |
| Trips with a tip of more than 20 dollars | 52,077 |

#### Task 3 · Aggregate with groupBy

Per payment type (0 = flex fare, 1 = credit card, 2 = cash, 3 = no charge, 4 = dispute):

| payment_type | nb_trips | avg_fare | avg_tip |
|---|---|---|---|
| 0 | 649,382 | 18.95 | 1.04 |
| 1 | 7,180,743 | 18.58 | 4.19 |
| 2 | 1,290,761 | 17.91 | 0.00 |
| 3 | 43,895 | 7.35 | 0.01 |
| 4 | 132,641 | 1.33 | 0.05 |

Per day of the week (1 = Sunday, ..., 7 = Saturday):

| day_of_week | Day | nb_trips | avg_duration_min |
|---|---|---|---|
| 1 | Sunday | 1,180,007 | 14.43 |
| 2 | Monday | 1,102,483 | 15.47 |
| 3 | Tuesday | 1,266,555 | 15.70 |
| 4 | Wednesday | 1,393,657 | 16.11 |
| 5 | Thursday | 1,504,836 | 16.52 |
| 6 | Friday | 1,399,597 | 15.83 |
| 7 | Saturday | 1,450,287 | 14.52 |

| Question | Answer |
|---|---|
| Why is the average tip of cash trips close to 0? | The tip amount is recorded by the card payment system. When a passenger pays in cash, the tip is given by hand to the driver and the taxi meter does not record it, so `tip_amount` is almost always 0 for cash trips (average 0.0017 dollar). The real cash tips are not in the data. |

**Reading of the results:** Thursday is the busiest day and has the longest trips on average (16.5 min), while Sunday has the shortest trips (14.4 min). Working days have longer trips than the weekend, which suggests more traffic during the week.
### Phase B: advanced analysis (Tasks 4-6)

#### Task 4 · Join tables

The taxi trip dataset was joined with the taxi zone lookup table using `PULocationID` and `LocationID` to identify pickup boroughs and zones.

Average trip duration and distance by pickup borough:

| Borough | nb_trips | avg_duration_min | avg_distance |
|---|---:|---:|---:|
| Manhattan | 8,359,677 | 13.53 | 2.36 |
| Queens | 798,456 | 34.28 | 12.77 |
| Brooklyn | 87,347 | 31.39 | 5.93 |
| Unknown | 28,991 | 15.47 | 3.44 |
| Bronx | 21,100 | 37.24 | 7.62 |
| N/A | 1,614 | 32.29 | 10.75 |
| Staten Island | 160 | 26.65 | 11.31 |
| EWR | 77 | 26.77 | 12.09 |

The most frequent pickup and drop-off borough combinations:

| pickup_borough | dropoff_borough | nb_trips |
|---|---|---:|
| Manhattan | Manhattan | 7,863,549 |
| Queens | Manhattan | 470,655 |
| Manhattan | Queens | 246,218 |
| Manhattan | Brooklyn | 173,022 |
| Queens | Queens | 163,500 |
| Queens | Brooklyn | 121,269 |
| Brooklyn | Brooklyn | 44,265 |
| Brooklyn | Manhattan | 29,947 |
| Manhattan | Bronx | 25,461 |
| Queens | N/A | 22,729 |

A left anti join was used to find zones with no recorded pickup trips. Four zones were identified: Governor's Island/Ellis Island/Liberty Island (IDs 103 and 104), Arden Heights (ID 5), and Great Kills Park (ID 110).

**Reading of the results:** Manhattan has the highest number of pickup trips by far. It also represents the most frequent origin and destination borough combination.

#### Task 5 · Busiest routes (Spark SQL)

Spark SQL was used to find the 10 busiest pickup-to-drop-off zone routes, considering only routes with at least 1,000 trips.

| pickup_zone | dropoff_zone | trip_count | avg_duration_min |
|---|---|---:|---:|
| Upper East Side South | Upper East Side North | 64,070 | 7.16 |
| Upper East Side North | Upper East Side South | 56,712 | 7.97 |
| Upper East Side North | Upper East Side North | 44,842 | 4.83 |
| Upper East Side South | Upper East Side South | 41,825 | 5.72 |
| Midtown Center | Upper East Side South | 30,997 | 9.08 |
| Lincoln Square East | Upper West Side South | 26,869 | 6.18 |
| Upper East Side South | Midtown Center | 26,672 | 9.26 |
| Upper West Side South | Lincoln Square East | 26,599 | 6.03 |
| Midtown Center | Upper East Side North | 26,370 | 13.07 |
| Upper West Side South | Upper West Side North | 25,554 | 5.12 |

**Reading of the results:** The busiest routes are concentrated in Manhattan, especially between the Upper East Side zones. Most of the top routes connect nearby zones and have relatively short average trip durations.

#### Task 6 · Time-based analysis and visualization

The trips were grouped by pickup hour to study changes in taxi activity and average trip duration throughout the day.

| Question | Answer |
|---|---|
| Busiest hour | 18:00 (6 PM), with 673,582 trips |
| Least busy hour | 04:00 (4 AM), with 53,763 trips |
| Longest average duration | 15:00 (3 PM), with 17.96 minutes |
| Shortest average duration | 02:00 (2 AM), with 11.91 minutes |

Two visualizations were created: a bar chart showing the number of trips by pickup hour, and a line chart showing the average trip duration by pickup hour.

**Reading of the results:** The number of trips reaches its highest level at 6 PM and its lowest level at 4 AM. Average trip duration is longest at 3 PM and shortest at 2 AM. This suggests that traffic is generally slower during the afternoon and lighter during the night.




---

## Phase C: Advanced Analysis (Tasks 7-9)

### Task 7 · Window Functions

#### 7.1 Top 3 Pickup Zones per Borough

Window functions were used to rank pickup zones within each borough according to the number of taxi trips. The top three zones for each borough were selected.

| Borough | Pickup Zone | Location ID | Trips | Rank |
|:---|:---|---:|---:|---:|
| Bronx | Mott Haven/Port Morris | 168 | 1,785 | 1 |
| Bronx | Co-Op City | 51 | 1,197 | 2 |
| Bronx | East Concourse/Concourse Village | 69 | 1,133 | 3 |
| Brooklyn | Downtown Brooklyn/MetroTech | 65 | 5,396 | 1 |
| Brooklyn | Brooklyn Heights | 33 | 4,823 | 2 |
| Brooklyn | Williamsburg (North Side) | 255 | 4,173 | 3 |
| EWR | Newark Airport | 1 | 77 | 1 |
| Manhattan | Midtown Center | 161 | 446,499 | 1 |
| Manhattan | Upper East Side South | 237 | 433,516 | 2 |
| Manhattan | Upper East Side North | 236 | 409,783 | 3 |
| N/A | Outside of NYC | 265 | 1,614 | 1 |
| Queens | JFK Airport | 132 | 415,297 | 1 |
| Queens | LaGuardia Airport | 138 | 280,562 | 2 |
| Queens | East Elmhurst | 70 | 36,873 | 3 |
| Staten Island | Arrochar/Fort Wadsworth | 6 | 42 | 1 |
| Staten Island | South Beach/Dongan Hills | 214 | 15 | 2 |
| Staten Island | Bloomfield/Emerson Hill | 23 | 15 | 3 |
| Unknown | N/A | 264 | 28,991 | 1 |

**Reading of the results:**

Manhattan and Queens have the highest pickup activity. Midtown Center is the busiest pickup zone in Manhattan, while JFK Airport leads in Queens. The results show a strong concentration of taxi pickups in major commercial and airport areas.

#### 7.2 Daily Trips and 7-Day Moving Average

A 7-day moving average was calculated to analyze daily taxi demand and identify variations in trip activity over time.

| Indicator | Result |
|:---|:---|
| Highest number of daily trips | March 9, 2024 – 132,431 trips |
| Lowest number of daily trips | January 7, 2024 – 65,698 trips |
| Largest negative difference from the 7-day average | February 13, 2024 – approximately 29,471 fewer trips |
| Largest positive difference from the 7-day average | February 14, 2024 – approximately 18,963 additional trips |

The moving average helps smooth daily fluctuations and makes changes in taxi demand easier to identify.

**Visualization: Daily Taxi Trips and 7-Day Moving Average**

![Daily Taxi Trips and 7-Day Moving Average](figures/daily_trips_moving_average.png)

**Reading of the results:**

The results show fluctuations in daily taxi demand, with a general increase in activity from January to March. March 9 recorded the highest number of trips, while January 7 recorded the lowest. The moving average provides a clearer view of the overall trend.

---

### Task 8 · Performance Comparison: Parquet vs CSV

The original Parquet dataset was converted into CSV format. Both formats were then tested using the same cleaning operations and Task 3 aggregations.

The benchmark included:
- Reading the dataset.
- Applying the same data cleaning steps.
- Aggregating trips by payment type.
- Aggregating trips by day of the week.

**Execution Time Comparison:**

| File Format | Execution Time (seconds) |
|:---|---:|
| Parquet | 3.84 |
| CSV | 74.65 |

Both formats produced the same number of aggregation groups:
- Payment type: 5 groups.
- Day of the week: 7 groups.

**Performance Analysis:**

Parquet completed the operations in 3.84 seconds, while CSV required 74.65 seconds.

Parquet was approximately 19.44 times faster than CSV, reducing execution time by approximately 94.86%.

This difference is due to the columnar storage structure of Parquet, which allows Spark to read and process data more efficiently. In contrast, CSV is a text-based format that requires additional parsing and data type conversion.

**Conclusion:**

Parquet is significantly more efficient than CSV for large-scale data processing with Apache Spark.

---

### Task 9 · Busy Hours of Each Zone (Heatmap)

A heatmap was created to analyze taxi pickup activity across different zones and hours of the day.

The trip dataset was joined with the taxi zone lookup table using the pickup location ID. Trips were then grouped by borough, zone, and pickup hour, and the number of trips was calculated for each group.

The heatmap represents:
- **X-axis:** Pickup hour (0–23).
- **Y-axis:** Borough and taxi zone.
- **Color intensity:** Number of taxi trips. Darker and warmer colors indicate higher pickup activity.

**Visualization: Busy Hours by Taxi Zone**

![Busy Hours by Taxi Zone Heatmap](figures/busy_hours_by_zone_heatmap.png)

**Reading of the results:**

The heatmap shows that taxi demand is concentrated in Manhattan, where several zones have significantly higher pickup activity than other boroughs.

Midtown East, Upper East Side South, and Kips Bay show particularly high pickup activity, especially during daytime and afternoon hours.

Some Queens zones, such as Jackson Heights and LaGuardia Airport, also show noticeable taxi activity.

In contrast, most zones in the Bronx, Brooklyn, and Staten Island have relatively lower pickup counts.

**Conclusion:**

Taxi demand varies according to both location and time of day, with a strong concentration of pickups in central Manhattan.

---

## Overall Conclusion (Tasks 1-9)

This project analyzed NYC Yellow Taxi trips from January to March 2024 using Apache Spark.

The analysis covered data cleaning, filtering, aggregation, joining taxi zone information, identifying the busiest routes, analyzing hourly and daily patterns, applying window functions, comparing Parquet and CSV performance, and visualizing busy hours across taxi zones.

The results show that Manhattan is the main center of taxi activity, with demand varying throughout the day and across different zones.

The performance comparison also demonstrated that Parquet is considerably faster than CSV for the tested Spark operations.

Overall, Apache Spark provided an effective framework for processing and analyzing large-scale taxi trip data.
