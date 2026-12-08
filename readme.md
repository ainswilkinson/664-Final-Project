## Measuring and Visualizing the Relationships between Census and Air Quality Data
<br>
This project analyzes and visualizations relationships between Census variables and averaged air quality sampling data retrieved from the EPA's AirNow API across US locations in order to discover and examine trends. The Census data is specifically sourced from the American Community Survey from 2024 and includes variables such as population, income, occupation, mode of transportation, race, and household fuel sources. Findings show that factors such as modes of transportation and race do not have a direct link to local air quality. Certain industries and household fuel sources show a link to decreased air quality. 
<br>
<br>
The motivation behind this project is to target socioeconomic or household factors that are influential in air quality for US citizens and their home regions. Factors that show a correlation with decreased air quality are of highest interest. 
<br>
<br>
[Data Collection Page](data-collection.md)
<br>
<br>
[Data Manipulation Page](data-manipulation.md)
<br>
<br>
[Results](results.md)
<br>
<br>
### Libraries: 
- Census, US, Addfips, Pandas, Plotly, Statsmodel, SciPy, Time, Requests
<br>
    
### Workflow - Data collection:
Grabbing Census data using the Census API and US library in Python
- Passed variables for population, median income, all included modes of transportation, all included employee industries, all races, and all household fuel options through an API query aggregated at the county level.<br>

Connecting Census counties to latitude/longitude data
- Using the addfips library, made a list of all US county FIPS codes. Looped through a csv of all US county FIPS codes and their central coordinates and connected with the FIPS list, making a final list of all US county FIPS codes and their central coordinates.<br>

Using the EPA AirNow API
- Looped through the Census dataset to hit the right amount of counties. Used the FIPS/coordinate list for coordinates. The API required a min/max range for lat/longitudes, so the loop took each coordinate and added 0.5 to each direction which creates an area of roughly 3,500 miles. This is enough space to include various air quality sampling stations in order to get an average, but differs from the real size of any given county. Sent requests with these coordinates and the dates of 2024-09-10 to 2024-09-20 to get a 10-day average. Output of the loop is two lists: FIPS codes in order and calculated average AQI.<br>

Merging data
- Put the FIPS/average AQI lists together to make a table and merged this with Census data through FIPS code. Final output is a dataset of all Census county variables (in percentage form) and average AQI for a roughy 3,500 sq mile area.<br>
<br>

### Workflow - Data manipulation: 
Visualizations
- Used plotly library to create scatterplots of each variable against average AQI. First loop creates scatterplots with a trend line overlay. Second loop creates scatterplots color coded by income group (categorical variable made up of lower, middle, higher). Third loop creates scatterplots color coded by county population size (categorical variable made up of 1 = small, 2 = medium, 3 = large).

Regression model
- Used statsmodel library to print the slope, intercept, R-squared and P-value for each variable against average AQI.
- Created a linear regression model of the four variables with strongest correlations to worse average air quality. Two of which are industries and the other two are household fuel sources.
<br>
<br>

### Further Uses: 
This code can be used for gathering air quality data with greater precision or for more specific areas. It lays out a mechanism for gathering Census data and connecting it with air quality data, and this can be used for any desired spatial scale. The data collected can also be used in other ways such as machine learning models to make predictions about air quality based on county characteristics and hence locate outstanding variables. Machine learning models based on this data may require more precise air quality sampling to be most accurate and useful.
<br>
<br>

### File list:
- "Final Project - Data Collection.ipynb" - this is the first main working Python notebook file used for collecting all Census and AirNow data. 
- "Final Project - Data Manipulation.ipynb" - this is the second main working Python notebook file for using the collected data in calculations and visualizations. 
- "uscounties3.csv" - this csv file contains the US counties and their central latitude/longitude coordinates.
- "cleaned_Final_census_air_data.csv" - this is the csv file of all data collected and after some light cleaning in Google Sheets to remove certain error/outlier median income values.
