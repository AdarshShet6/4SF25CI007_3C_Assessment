# When do people rent bikes?

On workdays, registered riders made nearly three times as many rentals at 8 a.m. as they did at noon. On weekends and holidays, casual riders were busiest at 2 p.m.

I used Python and pandas to explore how Capital Bikeshare rentals varied by time of day, rider type and weather in 2011 and 2012. You can [view the charts, tables and all 10 observations in the notebook](bike_sharing_eda.ipynb) directly on GitHub.

## What I found

| Question | Answer |
| --- | --- |
| Who rented the most bikes? | Registered riders accounted for 81.2% of all rentals. |
| How busy was a typical hour? | The median was 142 rentals. The busiest hour had 977. |
| How did the daily patterns differ? | On workdays, registered riders averaged 454.7 rentals at 8 a.m. and 159.5 at noon. On weekends and holidays, casual rentals peaked at an average of 139.6 at 2 p.m. |
| How did rentals vary with weather? | The median was 159 rentals per hour in clear or partly cloudy weather and 63 in light rain or snow. |
| How much did rentals grow? | Average rentals per recorded hour rose from 143.8 in 2011 to 234.7 in 2012, an increase of 63.2%. |

## About the data

Each row in [hour.csv](hour.csv) covers one recorded hour across the entire bike-share system. The date and hour are stored in `dteday` and `hr`. The two rider counts, `casual` and `registered`, add up to the total rentals, `cnt`. The other columns describe the calendar and weather.

I chose this dataset because it lets me compare both rider groups under the same conditions. The original CSV has **17,379 rows and 17 columns**. The [processed CSV](bike_sharing_processed.csv) keeps all 17,379 rows and adds 10 columns, bringing the total to **27**.

The original file comes from Hadi Fanaee-T's [Bike Sharing dataset](https://doi.org/10.24432/C5W894), published by UCI in 2013 under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). UCI lists 17,389 records. I used the count from the downloaded CSV.

## How I checked and cleaned the data

- I checked for blank cells, duplicate hours and incorrect rental totals. All three checks passed.
- All 22 readings of 0% humidity fell on March 10, 2011. I marked those readings as missing because they looked unreliable. I kept the rental counts for those hours.
- I checked unusually high rental counts and kept them when the two rider counts added up correctly.
- The file has 165 missing hours. I counted the hours recorded each day so incomplete days are easy to identify.

## The 10 columns I added

| Feature | Calculation and purpose |
| --- | --- |
| `day_type` | Use workingday and holiday to separate workdays, weekends and holidays. |
| `commute_window` | Group workday hours starting at 7–9 a.m. and 4–7 p.m. to compare morning and evening demand. |
| `temp_c` | Convert the UCI temperature scale to degrees Celsius using 47 × temp − 8. |
| `feels_like_gap_c` | Subtract temp_c from (66 × atemp − 16) to see how much warmer or cooler it felt. |
| `humid_80plus` | Mark humidity of 80% or more as high. Leave missing readings blank. |
| `casual_pct` | Divide casual rentals by total rentals and multiply by 100 to compare rider mix. Leave zero totals blank. |
| `busy_hour` | Flag counts above the third quartile (281 rentals) to identify busy hours. |
| `daily_rentals` | Add recorded rentals by date to compare daily totals. |
| `recorded_hours` | Count records by date to spot incomplete days before comparing totals. |
| `usual_rentals` | Average rentals by hour and day type to compare each hour with similar periods. |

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

A single hourly average hides the different schedules of casual and registered riders. The new columns make it easier to compare similar hours on workdays, weekends and holidays and see when the rider mix changes.

The data covers one system over two years. Only three hours had severe weather, so that group is too small for a reliable comparison. The patterns show when rentals changed, but they can't tell us whether weather or other factors caused those changes.
