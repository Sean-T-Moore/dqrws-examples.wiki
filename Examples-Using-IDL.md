# Examples Using IDL

```IDL
; create a new URL object
oUrl = OBJ_NEW('IDLnetUrl')
 
; Formulate a query. Example: Want to know time ranges when data from
; sgplssondeC1.c1 rh are known to be bad.
url = 'http://www.archive.arm.gov/dqrws/ARMDQR?datastream=sgplssondeC1.c1&varname=rh'
 
; Make the request and save the response into a string array.
response = oUrl->Get(url=url, /STRING_ARRAY)
```

To print the response, we can use:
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