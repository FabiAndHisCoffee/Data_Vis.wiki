# Introduction  
In this part of the wiki we want to explain how we modified our data to fit our initial question (see [Design process](http://enote.space/project_team/summary.html))

# Starting-point

We started with our CSV-Data from Assignment 2.  
In this csv each institution was mapped to a german state with the help of their address (city). 
The file we used for merging can be found here: [City to Bundesland](https://github.com/andrena/java8-workshop/blob/master/demos/Liste-Staedte-in-Deutschland.csv)

# Map 1 (Number of projects per institution)
For the maps we used a geojson file of Germany, which can be found here: [Germany.geojson](https://github.com/isellsoap/deutschlandGeoJSON)  
We then used the groupBy function in python to count how many projects each institution has in the total data set.   
Because we wanted to map each institution at their geographic location we used additional data to map each institution to their coordinate.
We used the Rest API and openstreetmap for this: We linked each institution address to their geographic location. 

# Map 2 (Research funding per state (right side))
We found additional data for this here : [Research Funding per state](https://www.destatis.de/DE/Themen/Gesellschaft-Umwelt/Bildung-Forschung-Kultur/Forschung-Entwicklung/Tabellen/fue-ausgaben-bip-zeitreihe.html)  
We then took the average of the 3 years (2015,2016,2017) and mapped it to each state.  


# Running bar chart
Our goal was to show how the number of running projects changed in each state over the years.  
We merged the file which contained the project, their institutions, starting year and end year (extracted_project_data -----------TODO----------) with our file that mapped institutions to states.
   
##  Handling missing data 
We noticed that a lot of projects did not have a starting year and/or ending year.  

When there is no ending year given, we assumed that these projects are still running.  
When there is no starting year, we assumed that they started before Gepris kept track of the data (so before 1987).  
## Counting how many projects each state had running in each year  
We used pythons groupBy function to count how many projects in each year started in a given year.  
We used the same function for the end years.  
Now we merge these to files into a file that contained Name of state, year, number of projects started, number of projects ended.  
Now for each state we started at the first year (were projects were recorded) and added the number of projects to the next year and subtracted how many projects ended:  
For Example: **number_of_projects_running_1988** =**number_of_projects_started_1987** - **number_of_projects_ended_1987** + **number_of_projects_started_1988**  

Note to missing data: if there was no starting year we added the quantity of these projects to each year for the state.  
For 'funding_end_year' we insert 2020 if data is missing, because we assume that the projects are still being funded 