# Data descriptions

## s25_field_data.csv (Spring 2025 field season plant performance data)
419 rows; one row is one plant.
- sampling_date: date data was recorded
- species: 4-letter code for 8 focal species; represents first two letters of genus & species, respectively
- genus: genus name for shorthand labelling
- fullname: full scientific name of the species
- density: number of individual stems within a 15cm radius from the center of the plot (excluding focal individuals)
- block: 1-25 for 25 replicate blocks of 5 sown densities
- plot: unique plot ID tag
- sample: used to distinguish if multiple plants of the same species came from the same plot; e.g. if plot 816 has ACWR sample 1 & ACWR sample 2
- tag_in_bag: identifier code included when collecting plants to identify individuals when trait sampling
- max_height: maximum vegetative height of the focal plant (cm)
- infl_height_1: maximum inflorescence height of the focal individual (cm)
- infl_height_2: median inflorescence height of the focal individual (cm)
- infl_height_3: minimum inflorescence height of the focal individual (cm)
- num_infl: total number of inflorescences on the focal individual (count)
- seeds_per_infl: number of seeds per inflorescence (averaged from 1-5 seed heads depending on species) (count)
- fecundity: num_infl * seeds_per_infl for high fecundity species, direct counts of total fecundity for low fecundity species (count / calculation)
- canopy_length: longest axis of a top-down view of the plant canopy (cm)
- canopy_width: length of axis perpendicular to canopy_length (cm)

Source: self-collected data
BibTeX keys:

## sedgwick_wind_data.csv (wind gust & speed data from the Sedgwick Reserve weather station)
7488 rows; each row represents a snapshot of wind conditions in 10-second intervals over the dates plants were sampled
- time: timestamp of the date and time the data was recorded; in 10-second intervals 
- avg_speed_ms: mean wind speed over the prior 10-second interval (m/s)
- max_gust_speed_ms: maximum wind gust speed over the prior 10-second interval (m/s)

Source: UC Nature Sedgwick Reserve Dendra sensor data: 
        University of California Nature. (2026). Sedgwick Reserve, Dendra Science. 
        Retrieved December 1, 2026, from https://dendra.science.
BibTeX keys: dendradata

## WALD_data.csv (plant trait data for parameterizing dispersal model)
8 rows, each represents 1 species. Contains aggregated (mean) plant functional trait data.
- full_name: full scientific name of the species
- genus: genus name for shorthand labelling
- code: 4-letter code for 8 focal species; represents first two letters of genus & species, respectively
- height_mean_m: mean of maximum vegetative height (meters)
- height_sd_m: standard deviation of maximum vegetative height (meters)
- inflh_mean_m: mean of all recorded inflorescence heights (meters)
- inflh_sd_m: standard deviation of all recorded inflorescence heights (meters)
- mass_mean_g: mean seed mass for 100 indivdually weighed seeds (grams)
- mass_med_g: median seed mass for 100 individually weighed seeds (grams)
- mass_sd_g: standard deviation of 100 individually weighed seeds (grams)
- tv_mean_ms: mean seed terminal velocity across 50 seeds (m/s)
- tv_sd_ms: standard deviation of seed terminal velocity across 50 seeds (m/s)

Source: self-collected data
BibTeX keys: 
