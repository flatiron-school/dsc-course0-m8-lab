# Aviation Accident Analysis

Analysis of aviation accident records (1948-2023) to help an airline/aircraft insurer identify which aircraft makes and models have the lowest rates of total destruction and serious or fatal passenger injury *when an accident occurs*, and which conditions affect those outcomes. Completed as a summative lab for the Flatiron School AI & Data Science program.

**Client requirements**
- Only aircraft that could still be in service: records from **1983 onward** (assuming a 40-year maximum lifetime).
- **Separate results for small and large aircraft**, split at 20 estimated passengers.
- Statistically robust comparisons: only groups with enough records are included.

## Data

Source: Kaggle (add dataset name/link). Key columns: `Make`, `Plane.Type.ID`, `Estimated.Total.Passengers`, `Likelihood.of.Serious/Fatal.Injury`, `Aircraft.Destroyed`, `Aircraft.damage`, `Weather.Condition`, `Broad.phase.of.flight`.

## Methodology

1. **Clean:** dropped records with no Make, standardized Make names, parsed dates, and kept makes with at least 50 records.
2. **Split** small vs. large aircraft at 20 passengers.
3. **Compare makes** by average injury fraction and destruction rate (mean of a 0/1 flag), keeping the 15 lowest in each size class.
4. **Plot distributions** (violin, strip, histogram) instead of relying on averages alone.
5. **Repeat by make and model** (`Plane.Type.ID`, at least 10 records).
6. **Examine weather and phase of flight** against aircraft damage.

## Key Findings

- **Large aircraft performed better,** with lower rates of serious/fatal injury and destruction.
- **Most accidents involve little or no serious injury.** Outcomes cluster at or near 0 with a long tail of severe accidents, so averages hide the real distribution.
- **Poor weather (IMC) hurts small aircraft most,** with higher rates of substantial damage and destruction than large aircraft.
- **Landing and go-around** account for most substantial damage; destruction is more common in climb, maneuvering, and unspecified phases.

## Recommendations

- Favor large-aircraft makes for the lowest injury and destruction risk.
- Within each size class, prioritize makes with low rates **and** large record counts, since those results are the most reliable.
- Treat small-aircraft operations in poor weather as higher risk when pricing.
- Consider landing and go-around phases in risk assessment and follow-up study.

## Limitations

- **Accident data only.** There is no flight-hour or fleet-size data, so rates describe severity *given an accident*, not the chance