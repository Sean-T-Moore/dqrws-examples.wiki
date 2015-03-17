# Examples Using R
This R example will use the excellent 'httr' package that can be found at

https://github.com/hadley/httr

## Get DQR Time Ranges Using R
In this example, we query the web service in such a way that the response will be time in seconds since 1970 (the ARM standard). The response will be time ranges of incorrect data. We only need to specify the datastream name and the varname field as follows:
```R
library("httr")
URL <- 'http://www.archive.arm.gov/dqrws/ARMDQR?datastream=sgplssondeC1.c1&varname=rh'
response <- GET(URL)
```
## Checking the Connection Status Code
```R
stop_for_status(response) # exit if status not ‘okay’
```
Here we exit if the status code is anything but 'success'. This is done with the `stop_for_status` routine. We could also access the code directly with `response$status_code`.

## Parsing and Printing the DQR timeblocks
```R
timeblocks <- content(response,type="text/csv", header=FALSE, sep="|")
print(timeblocks) 
```
The resulting timeblocks dataframe will look something like this when printed:
<pre>
          V1         V2
1  944199060  944285400
2 1031333220 1031338440
3 1031290020 1031296680
4 1033644000 1033651200
5 1126265520 1126272720
</pre>
 
## Read in Some Data to Compare Against DQR timeblocks
```R
library(RNetCDF) 
file <- "C:/data/lssonde/sgplssondeC1.c1.20070105.173000.cdf"
nc <- open.nc(file)
dn<-read.nc(nc) # read all data fields into a single list
df<-data.frame(dn) # convert list into a data frame
ta<-dn$base_time[1]+dn$time_offset  # create a time array from (base_time+time_offset)
```

## Create Mask for Removing DQR affected records
```R
mask<-(ta < 0) # create a mask to be used to filter out records
for (iblocks in 1:length(timeblocks)) {
  mask<-mask | (ta >= timeblocks$V1[iblocks] & ta <= timeblocks$V2[iblocks])
}
```

## Set DQR affected records to NA to remove them
```R
df$rh[mask]<-NA
```
