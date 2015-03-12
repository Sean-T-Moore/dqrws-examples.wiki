# Examples Using IDL
## Get DQR Time Ranges

```IDL
; create a new URL object
oUrl = OBJ_NEW('IDLnetUrl')
 
; Formulate a query. Example: Want to know time ranges when data from
; sgplssondeC1.c1 rh are known to be bad.
url = 'http://www.archive.arm.gov/dqrws/ARMDQR?datastream=sgplssondeC1.c1&varname=rh'
 
; Make the request and save the response into a string array.
response = oUrl->Get(url=url, /STRING_ARRAY)
```

## Print DQR Time Ranges
```IDL
for i=0, n_elements(response)-1 do print, response[i]
```
<pre>
944199060|944285400
1031333220|1031338440
1031290020|1031296680
1033644000|1033651200
1126265520|1126272720
</pre>

## Filter Data based on DQRs
Here we use an IDL procedure called get_dqr_timeranges, available in the github [dqrws-examples](https://github.com/Sean-T-Moore/dqrws-examples) repository.

Time data is assumed to be in an array called ‘timedata’ and variable data is assumed to be in an array called ‘vardata’

```IDL
get_dqr_timeranges,$
    datastream=’sgplssondeC1.c1’,varname=’rh’,$
    searchmetric=’incorrect’,starttime=starttime,endtime=endtime,nranges=nranges

dqr_indexes = []
FOR ii=0, nranges-1 DO BEGIN
    dqr_indexes = [dqr_indexes, WHERE(timedata GE starttime[ii] AND $
    timedata LE endtime[ii], /NULL)]
ENDFOR 
IF N_ELEMENTS(dqr_indexes) GT 0 THEN $
    dqr_indexes = dqr_indexes[UNIQ(dqr_indexes, SORT(dqr_indexes))]
PRINT, vardata[dqr_indexes]
```
