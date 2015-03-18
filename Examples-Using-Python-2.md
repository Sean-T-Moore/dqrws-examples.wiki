# Examples Using Python 2
## Getting DQR Time Ranges
In order to fetch DQR Time Ranges using Python, the following code could be used:

```python
import urllib
url = "http://www.archive.arm.gov/dqrws/ARMDQR?datastream=sgplssondeC1.c1&varname=rh"
response = urllib.urlopen(url)
print "status code is: ", response.getcode()

# create a list to store each start and end time
timeblocks = []

#loop over each line returned from the object and parse
for line in response.readlines():
   timeblocks.append(line.replace('\r\n','').split('|'))
```
Then to view the list, we could do this:

`print timeblocks`
<pre>
[['944199060', '944285400'],['1031333220', '1031338440'], 
 ['1031290020', '1031296680'], ['1033644000', '1033651200'], 
 ['1126265520', '1126272720']]
</pre>
