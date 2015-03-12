# Examples Using Matlab

```Matlab
url = 'http://www.archive.arm.gov/dqrws/ARMDQR?datastream=sgplssondeC1.c1&varname=rh';

% read contents from url into a string
response = urlread(url);

% get indexes of \r\n in response string
match_indexes = regexp(response,'\r\n');

% remove the trailing \r\n from response 
response = response(1:match_indexes(end)-1);

% split response into a cell array on remaining \r\n
response = regexp(response, '\r\n', 'split');


% create array to store final start time and end time records
records = [];

% loop over each line in the response cell array
for line = response
    % split on the ’|’ character to get start and end time pairs
    records = [records, regexp(line, '\D', 'split')];
end
```

To print the first timeblock, use`disp(records{1});` which will result in:
<pre>'944199060'    '944285400'</pre>
