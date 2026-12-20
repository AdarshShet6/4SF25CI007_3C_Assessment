# Capital Bikeshare hourly demand

This project audits the hourly data, compares demand by time, weather and rider group, and exports
ten features for retrospective analysis.

## Dataset

Each row is one recorded hour of system-wide bike rentals in Capital Bikeshare, 2011–2012.
The counts describe casual and registered users; their sum is total rentals. The data link hourly
demand to time and weather. `instant` is a record ID; `dteday` and `hr` give the hourly key.
`yr`, `mnth`, `weekday`, `season`, `holiday` and `workingday` are calendar codes. Season is
kept as a code because the catalog and archive documentation disagree on its labels.
`weathersit` ranges from 1 (clear/few clouds) to 4 (severe conditions). `temp`, `atemp`, `hum`
and `windspeed` are normalized air temperature, apparent temperature, relative humidity and wind speed.

Fanaee-T, H. (2013). *Bike Sharing* [Dataset]. UCI Machine Learning Repository.
[DOI](https://doi.org/10.24432/C5W894) · [Source archive](https://archive.ics.uci.edu/static/public/275/bike+sharing+dataset.zip) ·
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
The original archive member `hour.csv` is byte-for-byte unchanged. The derived CSV applies the
cleaning and feature definitions below.

No CSV was supplied in the workspace. The instructor-listed Online Retail II CSV was listed
at 94.9 MB before feature engineering. UCI Bike Sharing was selected as the assignment
allows other datasets and both Bike Sharing files fit easily within the public upload limit.
[Size of the instructor-listed retail CSV](https://huggingface.co/datasets/attik/Online-Retail-II-UCI/blob/main/online_retail_II.csv)

## Files and reproducibility

| File | Purpose |
| --- | --- |
| `bike_sharing_eda.ipynb` | Executed notebook with audit tables, plots and observations |
| `hour.csv` | Original UCI hourly CSV, 1,156,736 bytes |
| `bike_sharing_processed.csv` | Cleaned records and ten new fields |
| `requirements.txt` | Versions used for verification |

From the repository directory, run these commands with Python 3.14.

```console
python -m venv .venv
```

Activate with `.venv\Scripts\Activate.ps1` on PowerShell or `source .venv/bin/activate` on Bash.

```console
python -m pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace bike_sharing_eda.ipynb
```

## Method and decisions

Parse dates and represent nominal codes as categories in memory. Audit the date against the
year, month and weekday codes, check working-day logic, verify unique hourly keys, and reconcile
registered plus casual rentals against the total. Preserve source codes in the CSV. Whitespace
and category spelling checks have limited scope here because all categories are numeric codes.

Treat reported zero humidity as suspect because all zero readings occur on one calendar day.
This is a conservative assumption, recorded as missing without imputation. Retain valid zero
wind speeds and user counts. The IQR rule flags unusual values for inspection. Preserve every
rental count, including valid high-demand hours. Missing hourly keys are diagnosed against a
complete hourly grid. The grid is used for lag calculations only, since an unreported hour has
unknown demand.

The downloaded archive member has 17,379 rows. The UCI catalog lists 17,389 instances.
The dimensions here come from the downloaded file.
The raw file has no missing cells or duplicate records. Cleaning adds 22 missing humidity cells.
The analysis summarizes numerical and categorical variables, compares demand distributions and
weather classes, then uses stratified hourly profiles and Spearman correlations.

### Quantified observations

1. Table 1 and Figure 1. Mean hourly rentals were 189.5, versus a median of 142. The distribution has a long upper tail.
2. Table 1. The 95th percentile of hourly demand was 563 rentals, and the maximum was 977.
3. Table 1. Registered riders accounted for 81.2% of all observed rentals.
4. Table 3 and Figure 1. Median demand was 159 in weather class 1 versus 63 in class 3.
5. Table 3. Severe weather class 4 covers only 3 hours, so its median rests on very little evidence.
6. Table 4. Average hourly demand was 143.8 in 2011 and 234.7 in 2012, a 63.2% increase.
7. Figure 2. On workdays, registered demand at 08:00 averaged 454.7 rentals, versus 159.5 at noon.
8. Figure 2. On nonworkdays, casual demand peaked at 14:00 at 139.6 rentals per recorded hour.
9. Figure 3. Temperature had a Spearman correlation of 0.57 with casual demand and 0.37 with registered demand.
10. Figure 3. Humidity and total rentals had a Spearman correlation of -0.36, calculated from hours with nonmissing humidity.

These are descriptive associations. The correlation between total rentals and either component also reflects their arithmetic relationship.

## Feature definitions

| Feature | Inputs and rule | Practical purpose |
| --- | --- | --- |
| timestamp | dteday + hr hours, in the source clock | Align observations to hourly joins |
| day_type | Holiday takes precedence; otherwise workingday selects Workday or Weekend | Separate holiday from ordinary weekend demand |
| commute_window | On working days, 07–09 is Morning and 16–19 is Evening, inclusive; otherwise Other | Isolate operational peak windows |
| feels_like_gap_c | (66 × atemp − 16) − (47 × temp − 8), degrees Celsius | Measure how different the apparent temperature feels |
| humid_80plus | Cleaned hum ≥ 0.80; missing humidity stays missing | Identify very humid hours using a fixed descriptive threshold |
| casual_share | casual ÷ cnt when cnt > 0 | Describe rider mix independently of demand volume |
| rentals_lag_24h | cnt at timestamp − 24 hours | Compare with the prior day's same hour |
| rentals_lag_168h | cnt at timestamp − 168 hours | Compare with the prior week's same hour |
| prior_24h_mean | Mean cnt from t−24h through t−1h, with at least 18 of 24 observations | Measure recent demand level despite limited gaps |
| change_vs_24h | cnt − rentals_lag_24h | Identify deviations from the previous day's same hour |

The current-hour counts and observed weather are retrospective. Forecasting just before an hour
starts would require excluding current-hour outcome features and using weather forecasts or
available observations. Historical demand features would also require timely reporting.

## Dimensions and verification

```text
Raw: 17,379 rows × 17 columns
Cleaned: 17,379 rows × 17 columns
Processed: 17,379 rows × 27 columns
CSV round trip passed (2,915,164 bytes).
Original SHA-256: e03de4ee4ef4dc376ac6e04bf829673c6269e8eba5c60fa121640fa2f829504f
```

## Limitations and conclusion

This analysis describes one bike-share system over two historical years. Missing hours
could reflect recording gaps or operating conditions. The timestamps have no explicit time-zone
offset. Weather classes are unevenly represented and year comparisons can reflect changes in the
system, calendar or weather. Season codes are preserved because the source descriptions differ.
The data contain no station-level, trip-level or rider-level detail. The results describe
associations in the observed hours and cannot establish causal effects.

The demand profiles show a strong workday morning peak among registered riders and a separate
nonworkday afternoon peak among casual riders. Use the engineered fields to compare time
windows, rider mix, apparent temperature and recent demand while keeping the gaps explicit.

## Submission

Inpulse requires a public GitHub repository named exactly `USN_SECTION`, with the student's
actual values substituted. The public repository uses the confirmed name [4SF25CI007_3C_Assessment](https://github.com/AdarshShet6/4SF25CI007_3C_Assessment).
