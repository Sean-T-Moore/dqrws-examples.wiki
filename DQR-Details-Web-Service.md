# DQR Details Web Service
You can use the PIFCARDQR2 web service to get the full details about a particular DQR. Just supply the DQR id to the ‘id’ parameter. For example, here we get details for DQR D020909.1:

https://www.db.arm.gov/cgi-bin/PIFCARDQR2/browse/GetID.pl?id=D020909.1

Which results in:
<pre>
DQR ID:         D020909.1
DQR SUBMITTER:  Barry Lesht
DATE SUBMITTED: 09-09-2002
DQR SUBJECT:    SGP/SONDE/C1 - Bad Temperature Sensor
SUGGESTIONS:    No fix.
QUALITY COLOR:  Red - Incorrect
PRB REVIEWED:   Y

DQR DESCRIPTION:
It appears that the temperature sensor broke upon launch and therefore the reported
temperature is approximately 40 degC too low.  
----------------------------------------
DQR DATASTREAM(S):
                sgplssondeC1.c1
                     rh
                     tdry
                sgpqmemwrcolC1.c1
                     integ_vap_sonde
                sgpsondewnpnC1.a1
                     dp
                     rh
                     tdry
                sgpsondewnpnC1.b1
                     dp
                     rh
                     tdry

START DATE/TIME: 09/06/2002 17:27 UTC       END DATE/TIME: 09/06/2002 18:54 UTC
----------------------------------------
LINK(s) (CARs and Attachments):
None

OTHER LINKS (DQRs, PIFs, DQPRs):
None
</pre>