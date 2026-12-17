# Aviation Accident Analysis

# Aviation Accident Data: Cleaning and Exploratory Analysis

This project cleans U.S. aviation accident records and explores accident outcomes by aircraft size, make, model, weather, and engine type. It contains two Jupyter notebooks:

- [`Aviation_Accidents_Cleaning.ipynb`](Aviation_Accidents_Cleaning.ipynb) loads, inspects, and cleans the source data, then saves an analysis-ready CSV.
- [`Aviation_Accidents_Data_Analysis.ipynb`](Aviation_Accidents_Data_Analysis.ipynb) summarizes and visualizes safety outcomes in the cleaned data.

## Project data

| File | Description |
| --- | --- |
| `data/AviationData.csv` | Source aviation accident dataset |
| `data/USState_Codes.csv` | U.S. state-name and abbreviation lookup |
| `data/AviationData_Cleaned.csv` | Cleaned dataset consumed by the EDA notebook |

The cleaned data contains **15,204 accident records** from **March 1983 through December 2022**. The cleaning notebook narrows the source data to U.S. airplane events involving professionally built aircraft and requires usable make and model values.

## Reproduce the analysis

Open the notebooks in Jupyter from the repository root and run their cells in order. The cleaning notebook expects `data/AviationData.csv` and writes `data/AviationData_Cleaned.csv`; run it before the analysis notebook if the cleaned file needs to be regenerated.

The notebooks use Python with Pandas, NumPy, Matplotlib, and Seaborn. Install those packages in the active Jupyter environment if they are not already available:

```bash
python -m pip install pandas numpy matplotlib seaborn
```

The source CSV is read with `encoding="cp1252"` because it contains legacy Windows-encoded characters.

## Cleaning workflow

The cleaning notebook:

1. Loads the source CSV and inspects its shape, data types, missingness, and descriptive statistics.
2. Parses event dates and keeps records dated 1983 or later, from the United States, categorized as airplanes, and not marked amateur-built.
3. Removes records without a make or model, normalizes make and model labels, and combines them into a unique aircraft-type identifier.
4. Converts passenger injury counts to numeric values. It estimates total occupants from reported fatal, serious, minor, and uninjured counts, and uses a fatal count embedded in `Injury.Severity` when the fatal-count field is missing.
5. Creates a fatal/serious injury fraction and a binary aircraft-destroyed indicator.
6. Standardizes selected categorical fields and imputes missing engine counts from aircraft type, then make, then the overall mode.
7. Removes columns with more than 50% missing values after filtering and writes the cleaned CSV.

Missing passenger counts remain unknown when no occupant count is reported. Consequently, injury-rate comparisons use only records with a calculable injury fraction.

## Exploratory analysis

Aircraft are segmented using the recorded total-occupant estimate:

- **Small:** 20 occupants or fewer (**14,799 records**)
- **Large:** More than 20 occupants (**403 records**)
- **Unclassified:** 2 records with no usable occupant estimate

The analysis compares mean fatal/serious injury fractions and destroyed-aircraft fractions across makes and make/model types. Make comparisons require at least 20 usable accident records; model comparisons require at least 10. Weather and engine-type summaries include accident counts to make the sample sizes visible.

### Accident records by aircraft size

![Accident record counts by aircraft size](docs/images/records_by_aircraft_size.png)

### Make-level injury and destruction fractions

These are descriptive rates among accident records, not estimates of risk per flight or per aircraft-hour.

**Small aircraft**

![Small aircraft make-level injury and destruction fractions](docs/images/small_make_safety.png)

**Large aircraft**

![Large aircraft make-level injury and destruction fractions](docs/images/large_make_safety.png)

### Outcomes by weather and engine type

![Injury and destruction fractions by weather condition](docs/images/outcomes_by_weather.png)

![Injury and destruction fractions by engine type](docs/images/outcomes_by_engine_type.png)

## Findings and interpretation

- In this dataset, **IMC** accident records have a higher mean fatal/serious injury fraction (**61.6%**) and aircraft destruction fraction (**32.9%**) than **VMC** records (**22.6%** and **6.4%**, respectively). This is an association in accident records, not evidence that weather alone caused the outcomes.
- Among engine types with at least 20 records, **Turbo Fan** records have a mean fatal/serious injury fraction of **8.2%** and destruction fraction of **5.3%**. **Reciprocating** records show **24.1%** and **6.9%**, respectively. Aircraft mission, size, and accident circumstances differ across engine groups, so this comparison is not causal.
- The make/model tables can be used to shortlist candidates for further investigation. Low observed rates—especially for groups near the minimum record threshold—should not be treated as proof that an aircraft is safer.

## Important limitations

- The dataset contains **accidents and incidents**, not the total number of flights, flight hours, aircraft in service, or passengers carried by each type. It cannot provide exposure-adjusted accident probabilities or fleet safety rates.
- The passenger denominator is estimated from reported occupant/injury counts. Missing counts and differences in reporting can affect comparisons.
- The fatal/serious injury fraction describes the share of estimated occupants recorded as fatally or seriously injured in an event. It is not a probability that an arbitrary passenger will be injured on a future flight.
- Make/model sample sizes are uneven, and the analysis is descriptive. No causal inference or statistical significance testing is claimed.
- “Professional build,” active service, and a 40-year maximum model lifetime are approximated through the notebook’s filters; the dataset does not independently verify current fleet status.
