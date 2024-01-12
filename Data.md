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
* NO2 (Nitrogen dioxide) (Missing values : 2189)
> * number density : Total vertical column of NO2 (ratio of the slant column density of NO2 and the total air mass factor) 
> * slant (number density)
> * absorbing aerosol : Aerosol index (at wavelengths 354/388, i.e. the OMI pair)
> * cloud fraction : Effective cloud fraction
> * ~sensor altitude~
> * ~sensor azimuth~
> * ~sensor zenith~
> * ~solar azimuth~
> * ~solar zenith~
> * stratospheric (number density) : stratospheric vertical column of NO2
> * tropopause pressure : Pa
> * tropospheric (number density) : tropospheric vertical column of NO2

* *Max tropospheric density much higher than stratospheric and much likely correlated to NO number density*
* *Though tropospheric NO2 is our point of interest but it has 6520 more data missing compared to number density*
* *Suggestion : Number density*

* O3 (Stratospheric ozone) (Missing values : 283)
> * number density : Total atmospheric column of O3 between the surface and the top of atmosphere (mol/m^2)
> * effective temp : Ozone cross section effective temperature (K)
> * cloud fraction : Effective cloud fraction
> * ~sensor azimuth~
> * ~sensor zenith~
> * ~solar azimuth~
> * ~solar zenith~

* *Temp in ozone is not related to ground temp*
* *Higher temperatures are generally associated with higher ozone levels*
* *PM2.5 and O3 exhibit a nonlinear relationship such that O3 increases with PM2.5 at low to moderate 24 h PM2.5*
* *Ozone may contribute to the formation or transformation cfertain aerosols, including PM2.5*
* *Suggestion : number density*

* CO (Carbon monoxide) (Missing Values: 5423)
> * number density : CO column density (mol/m^2)
> * cloud height : Scattering layer height.
> * ~sensor altitude~
> * ~sensor azimuth~
> * ~sensor zenith~
> * ~solar azimuth~
> * ~solar zenith~
* CO H2O
> * number density : Water vapor (mol/m^2)

* *CO can be tracer for combustion sources that also emot particulate matter, such vehicular emission*
* *Water vapor concentration can lead to the condensation of water droplets, forming clouds*
* *Cloud height influence distribution of water vapor and can affect the transport and dispersion of pollutants*

* *Suggestion : number of density*

* HCHO (Formaldehyde) (Missing Values : 7425)
> * slant (number density) : HCHO slant column number density.
> * cloud fraction
> * ~sensor azimuth~
> * ~sensor zenith~
> * ~solar azimuth~
> * ~solar zenith~
> * tropospheric (number density) : Tropospheric HCHO column number density.
> * tropospheric (number density amf) : Tropospheric air mass factor.

* *Suggestion : Tropospheric density*

* Cloud (Missing Values : 1522)
> * base height : Cloud base height
> * base pressure : Cloud base pressure (Pa)
> * fraction : Retrieved effective radiometric cloud fraction (Fraction)
> * optical depth : Retrieved cloud optical depth
> * top height : Retrieved altitude of the cloud top (m)
> * top pressure : Retrieved atmospheric pressure at the level of cloud top (Pa)
> * ~sensor azimuth~
> * ~sensor zenith~
> * ~solar azimuth~
> * ~solar zenith~
> * surface albedo : Surface albedo

* *Cloud height and pressure has strong negative relation*
* *Missing Values for fraction are just 374*
* *Target has best correlation with top pressure*
* *High cloud cover and low cloud bases may trap pollutants*
* *Surface albedo refers to the reflectivity of clouds, representing the fraction of sunlight that is reflected back into space*
* *High PM2.5 levels may lead to reduced visibility and altered light absorption properties*
* *Suggestion : top pressure, top height(?), cloud fraction, surface albedo (?)*

* AER
> * absorbing aerosol : A measure of the prevalence of aerosols in the atmosphere.
> * ~sensor altitude~
> * ~sensor azimuth~
> * ~sensor zenith~
> * ~solar azimuth~
> * ~solar zenith~

* *Aerosols are tiny particles. PM2.5 is a type of aerosol.*
* *Suggestion : absorbing aerosol*

* SO2 (Sulfur dioxide) (Missing Values : 7237)
> * number density
> * number density amf : Weighted mean of cloudy and clear air mass factor (amf) weighted by intensity-weighted cloud fraction.
> * slant number density : SO2 ring corrected slant column number density
> * absorbing aerosol (Missing values : 7308) : A measure of the prevalence of aerosols in the atmosphere 
> * cloud fraction
> * ~sensor azimuth~
> * ~sensor zenith~
> * ~solar azimuth~
> * ~solar zenith~

* *There might be strong correlation if both pollutants share common sources, such as certain industrial processes*
* *Suggestion : slant number density, absorbing aerosol(?check)*

* CH4 (Methan) (Missing Values : 24765)
> * volume mixing ratio dry air : Column-averaged dry air mixing ratio of methane, as parts-per-billion (Mol fraction)
> * aerosol height : Aerosol height parameter in the CH4 retrieval
> * aerosol optical depth : aerosol optical thickness in the SWIR band
> * ~sensor azimuth~
> * ~sensor zenith~
> * ~solar azimuth~
> * ~solar zenith~

* *Might not show strong correlation since they often have different sources.*
* *Strong correlation between volume and aerosol height*
* *Though target has the best correlation with optical depth 8%*
* *Suggestion : ???*


# Missing values
## Weather data
No missing values

## Pollution data


# Distributions

