_In response to an email form Ashely Collier-Oxandale._

----

# PAS -- Purple Air Synoptic

Raw, instantaneous data from that we use primarily for the per-sensor location metadata. But it is also handy for quick interactive maps.

A PAS object is being automatically generated daily at 4am.

**Colors** -- I agree completely that it is inappropriate to show this data with AQI colors and breaks. An excellent resource on human perception of colors in data graphics is here: https://journals.ametsoc.org/doi/full/10.1175/BAMS-D-13-00155.1

We have a couple of options for how to proceed on this:
* palette: We will provide a couple of options for your perusal. Monochromatic might be fine if we don't have too many breaks. Choosing a two-color palette similar to those used for temperature and humidity might also be nice.
* breaks:  Human's are actually pretty terrible with continuous color palettes so, unless the intent is to make the maps purely qualitative, I would limit the number of breaks to 9-13.
* user choice: We will provide you guys with a couple of choices and you can whittle them down to your favorites.

**Spatial Metadata** -- We will add the public columns you request. 
* Community Region -- Names will be derived from the SC**_## label
* Air District -- For air basins we will have to use CARB spatial data to identify which basin each sensor is in.
* Sensor Manufacturer -- "Purple Air"  
* Target Pollutant -- PM (2.5?)
* Technology Type -- "consumer-grade"
* Model -- The "sensorType" value for all the SCAQMD sensors is "PMS5003+PMS5003+BME280". But the full suite of sensorTypes from Purple Air includes:

```
> sort(unique(pas$sensorType))
 [1] "PMS1003+"                    "PMS1003+BME280+LED"         
 [3] "PMS1003+BME280+PUB"          "PMS1003+BME280+PUB+"        
 [5] "PMS1003+HDC1008+PUB+"        "PMS1003+HTU21D+PUB"         
 [7] "PMS5003+BME280+PUB"          "PMS5003+BME280+PUB+GROUP+04"
 [9] "PMS5003+PMS5003"             "PMS5003+PMS5003+BME280"     
[11] "PMS5003+PMS5003+BME280+KIT"  "PMS5003+PMS5003+BME280+LED" 
[13] "PMS5003T+PMS5003T+BME280"
```
 
I would recommend just leaving the sensorType field as it is but we can certainly add a Model field if you let us know what you want each of these sensorTypes to be called.
* Project, Program, Agency -- There is no way to hide information in an open source project. But, when working with this data internally, it would only be a couple of lines or R code to attach these fields to the SCAQMD sensors in a PAS object.

# PAT -- Purple Air Timeseries

Raw, time series data for a particular Purple Air sensor. This data will be further processed into AST and ASN objects. No QC has been performed on this data and pat_~ functions provide analyst level capabilities.

PAT objects cover longer time periods and we recommend storing between a month and a year's worth of data in each. Eventually, PAT objects will be automatically generated and updated every (hour?) for each SCAQMD sensor.

For the “pat” data, my understanding is that there are already plans in place to use the NowCast method to generate the AQI values

The NowCast method is a temporal damping method used on hourly data. It is very similar to a right aligned 3-hour rolling mean. Although we will provide access to NowCast smoothing, it won't magically QC or properly scale PurpleAir data. Although we have some ideas for basic QC, explained below, the scaling issue is still unresolved in all of the information I have come across.

# AST -- Air Sensor Timeseries

We are just beginning work on this type of object which will contain "harmonized", "QC'ed" data for a generic type of sensor. It will have the following characteristics:
regular time axis at 10, 15 or 60 minute intervals
* 1. PM2.5 values derived from raw data with QC and averaging dependent on the type of sensor
* 1. temperature values ditto
* 1. humidity values ditto
We are using the openair::timeAverage() function as seen in R/createASTimeseriesObject.R

After speaking with a statistician about the nature of Purple Air data, we intend to perform the following steps for a minimally useful, statistically sound QC to generate the AST object PM2.5 values:
* Remove extreme outliers form A channel and B channel separately.
* Create 10 minute average time series for A and B channel separately (~8 measurements).
* Apply a two-sample t-test to each 10 minute interval and determine the confidence level that the two means are different. If we are extremely confident they are different, something is wrong and we flag this interval as having bad data.
* Create 10 minute average time series by combining all A an B values.
* Replace flagged intervals with NA.

This is a statistically sound QC process that makes excellent use of the two-channel nature of PA sensors. We just don't know yet whether there will be enough measurements in 10 minute intervals for it to be successful.

For 60 minute intervals (conversation to an hourly time axis) I am highly confident it will work well.

The QC'ed AST data is what we believe is appropriate for public consumption and we intend to set up automatic processing of PAT into AST and build up an archive of AST data files, each with up to a year's worth of data for a single sensor.

# ASN -- Air Sensor Network

Cleaned up, PM2.5 only files that combine hourly (potentially sub-hourly) data for all the sensors in a community network. These files are functionally equivalent to the PWFSLSmoke package ws_monitor objects and will allow us to harness functionality from that package. ASN objects will contain up to a year's worth of data for tens to hundreds of sensors.

Working with ASN data files will make it much easier to generate maps and time series. For a map at a particular hour -- grab a row of data. For a time series for a particularly sensor -- grab a column of data.

The web services and interactive plots will presumably be built off of ASN data files unless you want web based access to raw, pre-QC data in which case we would use the PAT data files.
