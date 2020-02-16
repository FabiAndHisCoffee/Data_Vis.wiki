# Introduction  
In this part of the wiki we want to explain how we modified our data to fit our goal.

# Starting-point

We started with our CSV-Data from Assignment 2.  
In this csv each institution was mapped to a german state with the help of their address (city). 
The file we used for merging can be found here: [City to Bundesland](https://github.com/andrena/java8-workshop/blob/master/demos/Liste-Staedte-in-Deutschland.csv)

# Map 1 (Number of projects per institution (left side))
For the maps we used a geojson file of Germany, which can be found here: [Germany.geojson](https://github.com/isellsoap/deutschlandGeoJSON)  
We then used the groupBy function in python to count how many projects each institution has in the total data set.   
Because we wanted to map each institution at their geographic location we used additional data to map each institution to their coordinate.
This Data can be found here: ------------TODO---------------  

#Map 2 (Research funding per state (right side))
We found additional data for this here : ----------------TODO-------------
we then took the average of the 3 years (2015,2016,2017)

# Running bar char:

# Handling missing data

Remove row, when 'funding_start_year' empty
-unfortunatley we can not use this data

For 'funding_end_year' we insert 2020 if data is missing, because we assume that the projects are still being funded 