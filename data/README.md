# Data descriptions

## s25_field_data.csv (Spring 2025 field season plant performance data)
419 rows; one row is one plant.
- sampling_date: date data was recorded
- species: 4-letter code for 8 focal species; represents first two letters of genus & species, respectively
- genus: genus name for shorthand labelling
- density: number of individual stems within a 15cm radius from the center of the plot (excluding focal individuals)
- block: 1-25 for 25 replicate blocks of 5 sown densities
- plot: unique plot ID tag
- sample: used to distinguish if multiple plants of the same species came from the same plot; e.g. if plot 816 has ACWR sample 1 & ACWR sample 2
- tag_in_bag: identifier code included when collecting plants to identify individuals when trait sampling
- infl_height_1: maximum inflorescence height of the focal individual (cm)

Source: self-collected data
BibTeX keys:

## Sedgwick_wind_data.csv (wind gust & speed data from the Sedgwick Reserve weather station)
7488 rows; each row represents a snapshot of wind conditions in 10-second intervals over the dates plants were sampled
- time: timestamp of the date and time the data was recorded; in 10-second intervals 
- max_gust_speed_ms: maximum wind gust speed over the prior 10-second interval (m/s)

Source: UC Nature Sedgwick Reserve Dendra sensor data: 
        University of California Nature. (2026). Sedgwick Reserve, Dendra Science. 
        Retrieved December 1, 2026, from https://dendra.science.
BibTeX keys: dendradata

## WALD_data.csv (plant trait data for parameterizing dispersal model)
8 rows, each represents 1 species. Contains aggregated (mean) plant functional trait data.
- genus: genus name for shorthand labelling
- code: 4-letter code for 8 focal species; represents first two letters of genus & species, respectively
- inflh_mean_m: mean of all recorded inflorescence heights from the pilot study (meters)
- mass_mean_g: mean seed mass for 100 indivdually weighed seeds (grams)
- tv_mean_ms: mean seed terminal velocity across 50 seeds (m/s)

Source: self-collected data
BibTeX keys: 
