# Data overview
* 46,693 observations: 
> * 30,557 in train
> * 16,136 in test

In features train data: 
* 5 columns for target: ['target', 'target_min', 'target_max', 'target_variance', 'target_count']
* 77 features (identical in data): 
> * 3 variable for place & date
> * 6 weather related variables
> * 68 pollutant related features
>> * each pollutant has a set of variables

* we have 340 cities for a maximum of 3 months (january to march of 2020)

* not all cities appear in the dataset for every day. Noobs per city range between 3 and 94.

## Features in Data
* Place ID
* Date
* Target
* Precipitation
* Humidity
* Temperature
* Wind
* NO2 (Nitrogen dioxide)
* 03
* CO (Carbon monoxide)
* HCHO (Formaldehyde)
* Cloud
* AER
* SO2 (Sulfur dioxide)
* CH4 (Methan)

# Missing values
## Weather data
No missing values

## Pollution data
Many missing values, equal number by pollutant

# Distributions

