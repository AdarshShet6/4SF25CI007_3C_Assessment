# When do people rent bikes?

On workdays, registered riders made nearly three times as many rentals at 8 a.m. as they did at noon. On weekends and holidays, casual riders were busiest at 2 p.m.

I used Python and pandas to explore how Capital Bikeshare rentals varied by time of day, rider type and weather in 2011 and 2012. The [notebook](bike_sharing_eda.ipynb) includes the charts, code and all 10 observations. You can view the results on GitHub without installing anything.

## What I found

| Question | Answer | Where to look |
| --- | --- | --- |
| Who rented the most bikes? | Registered riders accounted for 81.2% of all rentals. | Table 1 |
| How busy was a typical hour? | The median was 142 rentals. The busiest hour had 977. | Table 1 and Figure 1 |
| How did the daily patterns differ? | On workdays, registered riders averaged 454.7 rentals at 8 a.m. and 159.5 at noon. On weekends and holidays, casual rentals peaked at an average of 139.6 at 2 p.m. | Figure 2 |
| How did rentals vary with weather? | The median was 159 rentals per hour in clear or partly cloudy weather and 63 in light rain or snow. | Table 3 |
| How much did rentals grow? | Average rentals per recorded hour rose from 143.8 in 2011 to 234.7 in 2012, an increase of 63.2%. | Table 4 |

## About the data

Each row in [hour.csv](hour.csv) covers one recorded hour across the entire bike-share system. The date and hour are stored in `dteday` and `hr`. The two rider counts, `casual` and `registered`, add up to the total rentals, `cnt`. The other columns describe the calendar and weather.

I chose this dataset because it lets me compare both rider groups under the same conditions. The original CSV has **17,379 rows and 17 columns**. The [processed CSV](bike_sharing_processed.csv) keeps all 17,379 rows and adds 10 columns, bringing the total to **27**.

The original file comes from Hadi Fanaee-T's [Bike Sharing dataset](https://doi.org/10.24432/C5W894), published by UCI in 2013 under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). UCI lists 17,389 records. I used the count from the downloaded CSV.

## How I checked and cleaned the data

- I checked for blank cells, duplicate hours and incorrect rental totals. All three checks passed.
- All 22 readings of 0% humidity fell on March 10, 2011. I marked those readings as missing because they looked unreliable. I kept the rental counts for those hours.
- I checked unusually high rental counts and kept them when the two rider counts added up correctly.
- Some hours were missing from the file. To compare 8 a.m. today with 8 a.m. yesterday, I matched dates and times. If yesterday's record was missing, I left the comparison blank.

## The 10 columns I added

| Column | How it works and why it helps |
| --- | --- |
| `timestamp` | Combines the date and hour so each record has an exact time for comparisons. |
| `day_type` | Groups days into workdays, weekends and holidays. Holidays take priority. |
| `commute_window` | Marks workday hours starting at 7–9 a.m. or 4–7 p.m. as morning or evening commute periods. All other hours are grouped together. |
| `feels_like_gap_c` | Shows how much warmer or cooler it felt than the air temperature. In °C, the difference is `(66 × atemp − 16) − (47 × temp − 8)`. |
| `humid_80plus` | Flags hours with at least 80% humidity. Missing readings stay blank. |
| `casual_share` | Divides casual rentals by total rentals to show the share made by casual riders. A zero total leaves this blank. |
| `rentals_lag_24h` | Looks up rentals at the same hour the day before. |
| `rentals_lag_168h` | Looks up rentals at the same hour one week earlier, matching the weekday too. |
| `prior_24h_mean` | Gives the average hourly rentals over the previous 24 hours when at least 18 hours have records. |
| `change_vs_24h` | Subtracts yesterday's same-hour count from today's count. A positive value means rentals increased. |

## How to run it

I used Python 3.14. Download or clone the repository, open the folder in VS Code and run these commands in the terminal.

```sh
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash. Then install the packages listed in [requirements.txt](requirements.txt).

```sh
python -m pip install -r requirements.txt
```

Open [bike_sharing_eda.ipynb](bike_sharing_eda.ipynb) in VS Code with the Jupyter extension, select the `.venv` kernel and click **Run All**. The last cell writes the processed CSV and reads it back to check the results.

You can also run the whole notebook from the terminal.

```sh
python -m nbconvert --to notebook --execute --inplace bike_sharing_eda.ipynb
```

## What the results tell us

A single hourly average hides the different schedules of casual and registered riders. The new columns make it easier to compare similar hours across days and weeks and see when the rider mix changes.

The data covers one system over two years. Only three hours had severe weather, so that group is too small for a reliable comparison. The patterns show when rentals changed, but they can't tell us whether weather or other factors caused those changes.
