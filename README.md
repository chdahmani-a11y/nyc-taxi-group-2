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





