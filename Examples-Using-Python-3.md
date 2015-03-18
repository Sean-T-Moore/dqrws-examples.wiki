## Examples Using Python 3
Python 3 has combined all the ways to parse, encode, and fetch URLs into the urllib library.
The method has changed somewhat from Python 2. Here we use urllib.request:

`from urllib.request import urlopen`

### Get DQR Time ranges
Build the URL, send the request, and store the response
```python
datastream="sgplssondeC1.c1"
varname="rh"
url = ''.join(("http://www.archive.arm.gov/dqrws/ARMDQR?datastream=",datastream,"&varname=",varname))
response = urlopen(url)
```
### Check the response status code
`print(response.getcode())`

### If request was successful, parse the response and store timeblocks for use in data filtering
```python
timeblocks = []
if response.getcode() == 200: 
  for line in response.readlines():
    timeblocks.append(line.decode().replace('\r\n','').split('|'))
```        
### Examining the Timeblocks
```
>>> print(timeblocks)
[['944199060', '944285400'], ['1031333220', '1031338440'], ['1031290020', '1031296680'], ['1033644000', '1033651200'], ['1126265520', '1126272720']]
```
