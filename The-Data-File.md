All data is stored in a CSV file at `/data/data.csv`. The fields used are:
- Department: An acronym for the department from which the data originated (e.g. APD = Atlanta Police Department)
- Chart: A [tokenized string](Tokenization) representing the data groupings (e.g. ps_crime_rates)
- Metric: The name of the metric being reported. This will appear in the chart legend.
- Date: Date of the observation in MM/DD/YYYY format. Will always be shown on the X axis.
- Volume: Integer representation of the datapoint. Will always be shown on the Y axis. (e.g. 4128, -23)
- Result: Decimal representation of the datapoint. Will always be shown on the Y axis. (e.g. .63)
- Explanation: This is a brief explanation for a particular value in a chart.  This will be shown on hover under the normal hover state data.

### Sample Data
```
Department,Chart,Metric,Date,Volume,Result,Explanation
AFR,emergency_response_ems,EMS,01/10/13,4209,0,
AFR,emergency_response_ems,EMS,02/10/13,3626,0,
AFR,emergency_response_ems,EMS,03/10/13,3957,0,
AFR,emergency_response_ems,EMS,04/10/13,3938,91,
AFR,emergency_response_ems,EMS,05/10/13,3919,75,
AFR,emergency_response_ems,EMS,06/10/13,4253,76,
AFR,emergency_response_ems,EMS,07/10/13,3714,78,
AFR,emergency_response_ems,EMS,08/10/13,3889,70,
AFR,emergency_response_ems,EMS,09/10/13,3763,0,
AFR,emergency_response_ems,EMS,10/10/13,3878,0,
AFR,emergency_response_ems,EMS,11/10/13,3771,0,
AFR,emergency_response_fire,Fire,01/10/13,134,0,
AFR,emergency_response_fire,Fire,02/10/13,128,0,
AFR,emergency_response_fire,Fire,03/10/13,0,0,Unseasonably Low Volume
AFR,emergency_response_fire,Fire,04/10/13,34,66,
AFR,emergency_response_fire,Fire,05/10/13,42,94,
AFR,emergency_response_fire,Fire,06/10/13,20,58,
AFR,emergency_response_fire,Fire,07/10/13,31,70,
AFR,emergency_response_fire,Fire,08/10/13,38,100,
AFR,emergency_response_fire,Fire,09/10/13,32,0,
AFR,emergency_response_fire,Fire,10/10/13,20,0,
AFR,emergency_response_fire,Fire,11/10/13,26,0,
```

All that is required to update this data is to commit a new file to `/data/data.csv`. 