## Get DQR Time Ranges Using R

This R example will use the excellent 'httr' package that can be found at

https://github.com/hadley/httr

In this example, we want the output to include time ranges in seconds since 1970 (the ARM standard) and to return time ranges of incorrect data, so we only need to specify the datastream name and the varname.
```R
library("httr")
URL <- 'http://www.archive.arm.gov/dqrws/ARMDQR?datastream=sgplssondeC1.c1&varname=rh'
response <- GET(URL)
stop_for_status(response) # exit if status not ‘okay’
timeblocks <- content(response,type="text/csv", header=FALSE, sep="|")
print(timeblocks) 
```

Notice that after issuing the request with `GET(URL)`, we exit if the status code is anything but 'success'. This is done with the `stop_for_status` routine. We could also access the code directly with `response$status_code`.

The resulting timeblocks dataframe will look something like this when printed:
<pre>
          V1         V2
1  944199060  944285400
2 1031333220 1031338440
3 1031290020 1031296680
4 1033644000 1033651200
5 1126265520 1126272720
</pre>
 


