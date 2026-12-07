# Electric Vehicles and Air Quality: Analysis & Dashboard

Group project for INFO 201 A (Autumn 2026) at the University of Washington. Group AF-9: Jeremy Zheng, Armin Maleki, and Aarav Chhabra.

This project asks whether more electric vehicles (EVs) go along with better air quality. We look at California, Texas, New York, Illinois, and Massachusetts in 2018, 2019, 2022, and 2023. The result is a Quarto dashboard written in R.

## Our Questions

1. How did EV registration shares change across the five states?
2. How did air quality change in those states over the same years?
3. Within each state, did higher EV shares go along with better air quality, and was the pattern similar across states?

## What We Found

- EV share rose in all five states. California was far ahead, going from 0.83% to 3.41%. The other four states ended between 0.89% and 1.34%.
- California was the only state where air quality improved on both measures. The other four states had slightly worse air in 2023 than in 2018.
- The link between EV share and air quality was not consistent. Only California showed a weak pattern toward cleaner air as EV share grew. Each state has only four years of data, so one year can change the result a lot.
- Our data cannot show that EVs caused any change in air quality. Weather, wildfires, and industry also matter.

## Data Sources

| Dataset | Source | What we used |
| --- | --- | --- |
| Annual Air Quality Index by County | [EPA AirData](https://aqs.epa.gov/aqsweb/airdata/download_files.html) | 2018, 2019, 2022, and 2023 files |
| Light-Duty Vehicle Registrations by State and Fuel Type | [DOE Alternative Fuels Data Center](https://afdc.energy.gov/vehicle-registration) | 2018, 2019, 2022, and 2023 tables |

We average the county air quality values within each state and year, then join them to the vehicle data by state and year. The final dataset has 20 rows: five states across four years.

We measure air quality two ways: the average county median AQI (lower is better) and the average county percentage of days with good air quality (higher is better). We measure EV adoption as the percent of registered light-duty vehicles that are fully electric.

## Files

| File | What it is |
| --- | --- |
| The `.qmd` file | The dashboard source code |
| The `.html` file | The rendered dashboard. Open it in any web browser |
| `final_cleaned_df.csv` | The joined and prepared dataset (20 rows) |
| `ev_air_quality.svg` | The image on the first page |

The `.qmd` reads `final_cleaned_df.csv` and `ev_air_quality.svg` from its own folder. Keep all of these files together.

## Dashboard Pages

1. **I: Introduce Your Topic.** Topic overview, our questions, and context for both datasets.
2. **II: Three Questions with Visualizations.** Data preparation, one section for each question with tables and charts, and a list of tools not covered in class.
3. **III: Conclusion.** Takeaways, limits, and future directions.
4. **IV: Group Information.** About our group and each member.

## Limits

- Five states do not tell us what is happening everywhere.
- Each county counts the same in our averages, so the results describe the average reporting county, not the average resident.
- We do not have data for 2020 and 2021.
- The vehicle counts are rounded to the nearest 100, so the EV shares are approximate.
- Looking at air quality and EVs together does not show cause and effect.
