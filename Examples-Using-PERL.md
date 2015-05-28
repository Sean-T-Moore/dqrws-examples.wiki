# Examples Using PERL
To make the query using the Practical Extraction and Reporting Language:
```Perl
use LWP::Simple;
$URL = "http://www.archive.arm.gov/dqrws/ARMDQR?datastream=sgplssondeC1.c1&varname=rh";
$response=get($URL);
```
To print the response:
```Perl
print "$response\n";
```
and you should get:
<pre>
944199060|944285400
1031333220|1031338440
1031290020|1031296680
1033644000|1033651200
1126265520|1126272720
</pre>