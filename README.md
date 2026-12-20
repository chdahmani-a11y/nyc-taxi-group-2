# NYC Taxi Trip Time · Group 2




### Phase A: main findings (Tasks 1-7)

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
