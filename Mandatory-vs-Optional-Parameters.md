# Mandatory vs Optional Parameters
## Mandatory
The minimum inputs to the ARMDQR web service are simply a datastream and measurement name.  These mandatory parameters are:

|Mandatory Parameter | Value | Example |
|------------------- | ----- | ------- |
|datastream | Any valid datastream |nsamfrsrC2.b1|
|varname | Any valid variable (measurement) from the specified datastream | direct_horizontal_broadband|

## Optional
Optional parameters, useful for customizing the response, are:

|Optional Parameters| Valid Values|Default Values|Number of Values Allowed|
|-------------------|-------------|--------------|------------------------|
|dqrfields|starttime, endtime, dqrid, metric, subject|	starttime, endtime|1 or more|
|responsetype|delimited, xml|delimited|1|
|searchmetric|incorrect, suspect, missing, transparent|incorrect|1 or more|
|timeformat|armtime, YYYYMMDD.hhmmss|armtime|1|
|sincetime|YYYYMMDD|19700101|1|

Also see [[Detailed Parameter Descriptions]]