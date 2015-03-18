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