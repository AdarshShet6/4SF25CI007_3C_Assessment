# Palmer Penguins data analysis

I used measurements from Palmer Archipelago penguins to compare body size across species, islands and sex. I chose this dataset because it includes real missing measurements and uneven species counts.

## Files

- [Notebook](penguins_eda.ipynb) with cleaning, charts, 11 findings and feature checks
- [Original CSV](penguins_raw.csv) with 344 rows and 17 columns
- [Processed CSV](penguins_processed.csv) with 342 rows and 27 columns
- [Requirements](requirements.txt) for running the notebook

Each original row records one penguin. I removed two rows with no body measurements and labelled the nine remaining missing sex entries UNKNOWN. The raw file uses about 82 KB in pandas. I found no exact duplicates or repeated penguin IDs within a study. Unavailable isotope values and blank comments stayed blank. [Palmer Penguins dataset and documentation](https://allisonhorst.r-universe.dev/palmerpenguins/doc/manual.html)

## What I found

- Gentoo penguins averaged 5,076 g. Adelie penguins averaged 3,701 g.
- Body mass and flipper length had a correlation of 0.87.
- The cleaned sample contains 151 Adelie, 123 Gentoo and 68 Chinstrap penguins. The notebook uses these counts for a separate SMOTE exercise. The processed CSV contains measured penguins.
- In this sample, all Gentoo records come from Biscoe and all Chinstrap records come from Dream. That overlap limits comparisons between islands.

## New features

| Feature | How it is made and used |
| --- | --- |
| egg_year | First four characters of the egg date, for comparisons across study years. |
| egg_month | Month from the egg date, for comparing nesting timing. |
| bill_ratio | Bill length divided by depth, to compare bill shape. |
| mass_per_flipper | Body mass divided by flipper length, in grams per millimetre. |
| long_flipper | 1 for flippers of 200 mm or longer, a fixed comparison threshold. |
| full_clutch | 1 if a full clutch was observed, 0 otherwise. |
| mass_gap | Body mass minus the mean for its species, in grams. |
| island_carbon_mean | Mean measured carbon isotope value for the island, for local comparison. |
| isotope_missing | 1 if either isotope value is missing, to flag incomplete measurements. |
| species_island_count | Number of retained records for the species and island, to show how well each group is represented. |

## Run the notebook

Open the repository folder in VS Code with the Python and Jupyter extensions. In your Python environment, install the packages and select that environment as the notebook kernel.

```sh
python -m pip install -r requirements.txt
```

Open the notebook and select **Run All**. The last cell saves and reloads the processed CSV.
