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
* Place ID x Date (0)
* Place ID (0)
* Date (0)

*Suggestion : Place ID , Date*

### Ground-based air Quality
* Target (0) : daily mean concentration (μg/m^3)
> * min (0) : min concentration
> * max (0) : max concentration
> * variance (0) : variance of the readings 
> * count (0) : total number (count) of sensor readings
* *Count value has just 9% correlation with target* 
* *Unit? retaining the 24- hour fine particle standard of 35 μg/m^3*


*Suggestion : Target*

### Global Forecast System
* Precipitable water (0) : Precipitable water for entire atmosphere (kg/m^2)

* Humidity (0)
> * relative : Relative humidity 2m above ground (%)
> * specific : Specific humidity 2m above ground (Mass fraction)

* Temperature (0) : Temperature 2m above ground (C)
* *Data shows min -34 C and max 37 C*

* Wind (0)
> * U : velocity toward east (+ from west, - from east)
> * V : velocity toward north

* *Target concentration mostly negative correlated with these features*
*Suggestion : Relative humidity, Temperature, both wind*

### Sentinel 5P Satellite
* NO2 (Nitrogen dioxide)
> * number density
> * slant (number density)
> * absorbing aerosol
> * cloud fraction
> * ~sensor altitude~
> * sensor azimuth
> * sensor zenith
> * solar azimuth
> * solar zenith
> * stratospheric (number density)
> * tropopause pressure
> * tropopause (number density)
* O3 (Stratospheric ozone)
> * number density
> * effective temp
> * cloud fraction
> * sensor azimuth
> * sensor zenith
> * solar azimuth
> * solar zenith
* CO (Carbon monoxide)
> * number density
> * cloud height
> * sensor altitude
> * sensor azimuth
> * sensor zenith
> * solar azimuth
> * solar zenith
* CO H2O
* HCHO (Formaldehyde)
> * slant (number density)
> * cloud fraction
> * sensor azimuth
> * sensor zenith
> * solar azimuth
> * solar zenith
> * tropopause (number density)
> * tropopause (number density amf)
* Cloud
> * base height
> * base pressure
> * fraction
> * optical depth
> * top height
> * top pressure
> * sensor azimuth
> * sensor zenith
> * solar azimuth
> * solar zenith
> * surface albedo
* AER
> * absorbing aerosol
> * sensor altitude
> * sensor azimuth
> * sensor zenith
> * solar azimuth
> * solar zenith
* SO2 (Sulfur dioxide)
> * number density
> * number density amf
> * slant number density
> * absorbing aerosol 
> * cloud fraction
> * sensor azimuth
> * sensor zenith
> * solar azimuth
> * solar zenith
* CH4 (Methan)
> * volume mixing ratio dry air
> * aerosol height 
> * aerosol optical depth
> * sensor azimuth
> * sensor zenith
> * solar azimuth
> * solar zenith

# Missing values
## Weather data
No missing values

## Pollution data


# Distributions

