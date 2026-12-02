# Data Collection

The final product of this section is a large dataset consisting of Census data such as income, industries, modes of transportation, race, and household fuel sources, as well as average air quality measurements aggregated by county for September 10th through 20th of 2024. 

Below is a picture of some of the final dataset. Many counties did not have nearby air quality sampling stations and therefore have no air quality data.

<img width="543" height="497" alt="image" src="https://github.com/user-attachments/assets/cc9bde26-6990-4244-930b-6bc75a43c362" />



### Census API



```python
# Libraries to load
from census import Census
from us import states
import addfips
import csv
from time import sleep
import requests
import pandas as pd

# Install personal Census key
c = Census("(insert Census API key)")

# All Census variable codes
variables = ("NAME", 
         "B01001_001E", 
         "B19013_001E", 
         "B08301_001E",
         "B08301_002E",
         "B08301_010E",
         "B08301_019E",
         "B08301_018E",
         "C24050_001E",
         "C24050_002E",
         "C24050_003E",
         "C24050_004E",
         "C24050_005E",
         "C24050_006E",
         "C24050_007E",
         "C24050_008E",
         "C24050_009E",
         "C24050_010E",
         "C24050_011E",
         "C24050_012E",
         "C24050_013E",
         "C24050_014E",
         "B02001_001E",
         "B02001_002E",
         "B02001_003E",
         "B02001_004E",
         "B02001_005E",
         "B02001_006E",
         "B03002_012E",
         "B25040_001E",
         "B25040_002E",
         "B25040_003E",
         "B25040_004E",
         "B25040_005E",
         "B25040_006E",
         "B25040_007E",
         "B25040_008E",
         "B25040_008E"
        )

# Make Census API request
data = c.acs5.state_county(variables, state_fips="*", county_fips="*")

# Convert output to individual lists
county = []
population = []
med_income = []
transport_total = []
car_truck_van = []
public_trans = []
walked = []
biked = []
work_total = []
agri_forest_mining = []
construction = []
manufacturing = []
wholesale_trade = []
retail_trade = []
trans_warehousing_util = []
information = []
finance_insur_estate = []
professional_sci_waste = []
ed_health_social = []
art_entertain_food = []
other = []
public_admin = []
race_total = []
white = []
black = []
native = []
asian = []
hawaii_pacific = []
hispanic = []
heating_total = []
utility_gas = []
tank_gas = []
electricity = []
fuel_oil_kerosene = []
coal = []
wood = []
solar = []
other_fuel = []

for i in data:
    county.append(i.get('NAME'))
    population.append(i.get('B01001_001E'))
    med_income.append(i.get('B19013_001E'))
    transport_total.append(i.get('B08301_001E'))
    car_truck_van.append(i.get('B08301_002E'))
    public_trans.append(i.get('B08301_010E'))
    walked.append(i.get('B08301_019E'))
    biked.append(i.get('B08301_018E'))
    work_total.append(i.get('C24050_001E'))
    agri_forest_mining.append(i.get('C24050_002E'))
    construction.append(i.get('C24050_003E'))
    manufacturing.append(i.get('C24050_004E'))
    wholesale_trade.append(i.get('C24050_005E'))
    retail_trade.append(i.get('C24050_006E'))
    trans_warehousing_util.append(i.get('C24050_007E'))
    information.append(i.get('C24050_008E'))
    finance_insur_estate.append(i.get('C24050_009E'))
    professional_sci_waste.append(i.get('C24050_010E'))
    ed_health_social.append(i.get('C24050_011E'))
    art_entertain_food.append(i.get('C24050_012E'))
    other.append(i.get('C24050_013E'))
    public_admin.append(i.get('C24050_014E'))
    race_total.append(i.get('B02001_001E'))
    white.append(i.get('B02001_002E'))
    black.append(i.get('B02001_003E'))
    native.append(i.get('B02001_004E'))
    asian.append(i.get('B02001_005E'))
    hawaii_pacific.append(i.get('B02001_006E'))
    hispanic.append(i.get("B03002_012E"))
    heating_total.append(i.get("B25040_001E"))
    utility_gas.append(i.get("B25040_002E"))
    tank_gas.append(i.get("B25040_003E"))
    electricity.append(i.get("B25040_004E"))
    fuel_oil_kerosene.append(i.get("B25040_005E"))
    coal.append(i.get("B25040_006E"))
    wood.append(i.get("B25040_007E"))
    solar.append(i.get("B25040_008E"))
    other_fuel.append(i.get("B25040_008E"))

# Get list of FIPS county codes in the same order as the Census results
af = addfips.AddFIPS()

fips_list = []
count = 0
for i in range(len(data)):
    fips_list.append(str(af.get_county_fips(county = county[int(f"{count}")].split(',')[0], state = county[int(f"{count}")].split(',')[1].lstrip())))
    count += 1

# Put together Census data with FIPS codes into a dataframe
df = pd.DataFrame({
    'County': county,
    'FIPS': fips_list,
    'Total Population': population,
    'Median Income': med_income,
    'Population (transportation)': transport_total,
    'Car, Truck, Van': car_truck_van,
    'Public Transportation': public_trans,
    'Walk': walked,
    'Bike': biked, 
    'Population (workers)': work_total,
    'Agriculture, forestry, fishing and hunting, and mining': agri_forest_mining,
    'Construction': construction,
    'Manufacturing': manufacturing,
    'Wholesale trade': wholesale_trade,
    'Retail trade': retail_trade,
    'Transportation and warehousing, and utilities': trans_warehousing_util,
    'Information': information,
    'Finance and insurance, and real estate, and rental and leasing': finance_insur_estate,
    'Professional, scientific, and management, and administrative, and waste management services': professional_sci_waste,
    'Educational services, and health care and social assistance': ed_health_social,
    'Arts, entertainment, and recreation, and accommodation and food services': art_entertain_food,
    'Other': other,
    'Public Administration': public_admin,
    'Population (race)': race_total,
    'White': white,
    'Black': black,
    'American/Alaskan Native': native,
    'Asian': asian,
    'Hawaiian and Pacific Islander': hawaii_pacific,
    'Hispanic/Latino origin': hispanic,
    'Heating fuel total': heating_total,
    'Utility gas': utility_gas,
    'Bottled or tank gas': tank_gas,
    'Electricity': electricity,
    'Fuel oil, kerosene, etc.': fuel_oil_kerosene,
    'Coal': coal,
    'Wood': wood,
    'Solar': solar,
    'Other fuel': other_fuel
})
```

### EPA AirNow API
```python
# Connect FIPS codes with their central latitude/longitude coordinates using a csv of counties + coordinates
fip_list = []
lat_list = []
long_list = []

with open("uscounties3.csv") as f:
    data = csv.reader(f)
    data_list = list(data)
    for i in range(len(df)):
        for n in data_list: 
            if (df['FIPS'][i]) == (n[3]):
                fip_list.append(df['FIPS'][i])
                lat_list.append(float(n[6]))
                long_list.append(float(n[7]))
            else:
                pass

lat_long_df = pd.DataFrame({
  'FIPS': fip_list,
  'Latitude': lat_list,
  'Longitude': long_list
})

# Use the FIPS and latitude/longitude coordinates to query the EPA AirNow API
key = "(insert API key)"
base = "https://www.airnowapi.org/"

start = "2024-09-10"
end = "2024-09-20"
query = f"startDate={start}&endDate={end}"

fips = []
average_aqi = []

from time import sleep
import requests

for i in range(#Census data range to hit each county. API limits to 500 queries per hour#):
   min_long = float(lat_long_df['Longitude'][i]) - 0.5
   min_lat = float(lat_long_df['Latitude'][i]) - 0.5
   max_long = float(lat_long_df['Longitude'][i]) + 0.5
   max_lat = float(lat_long_df['Latitude'][i]) + 0.5
   path = f"aq/dailydata/?{query}&parameters=ozone,pm25,pm10&minlon={min_long}&minlat={min_lat}&maxlon={max_long}&maxlat={max_lat}&dataType=A&monitortype=0&format=application/json&API_KEY={key}"
   r = requests.get(f"{base}{path}")
   p = r.json()
   count = 0
   aqi_add = 0
   for n in p:
        print(n)
        if isinstance(n, dict):
            aqi_add += int(n["aqi"])
            count += 1
        else:
            fips.append(lat_long_df['FIPS'][i])
            average_aqi.append(None)
    if n != "WebServiceError":
        average = aqi_add / count
        fips.append(lat_long_df['FIPS'][i])
        average_aqi.append(average)
    sleep(1)

# Put together the two list outputs of all those API queries and clean data
fips_aqi_df = pd.DataFrame({
    'FIPS': fips,
    'Average AQI': average_aqi})

for i in range(len(average_aqi)):
    if average_aqi[i] is not None:
        if average_aqi[i] <= 0:
            average_aqi[i] = None
```

### Convert Census data to percentages so that they are useful values for comparison.
```python
df['County'] = df['County']
df['FIPS'] = df['FIPS']
df['Total Population'] = df['Total Population']
df['Median Income'] = df['Median Income']
df['Population (transportation)'] = df['Population (transportation)']
df['Car, Truck, Van'] = df['Car, Truck, Van'] / df['Population (transportation)'] * 100
df['Public Transportation'] = df['Public Transportation'] / df['Population (transportation)'] * 100
df['Walk'] = df['Walk'] / df['Population (transportation)'] * 100
df['Bike'] = df['Bike'] / df['Population (transportation)'] * 100
df['Population (workers)'] = df['Population (workers)']
df['Agriculture, forestry, fishing and hunting, and mining'] = df['Agriculture, forestry, fishing and hunting, and mining'] / df['Population (workers)'] * 100
df['Construction'] = df['Construction'] / df['Population (workers)'] * 100
df['Manufacturing'] = df['Manufacturing'] / df['Population (workers)'] * 100
df['Wholesale trade'] = df['Wholesale trade'] / df['Population (workers)'] * 100
df['Retail trade'] = df['Retail trade'] / df['Population (workers)'] * 100
df['Transportation and warehousing, and utilities'] = df['Transportation and warehousing, and utilities'] / df['Population (workers)'] * 100
df['Information'] = df['Information'] / df['Population (workers)'] * 100
df['Finance and insurance, and real estate, and rental and leasing'] = df['Finance and insurance, and real estate, and rental and leasing'] / df['Population (workers)'] * 100
df['Professional, scientific, and management, and administrative, and waste management services'] = df['Professional, scientific, and management, and administrative, and waste management services'] / df['Population (workers)'] * 100
df['Educational services, and health care and social assistance'] = df['Educational services, and health care and social assistance'] / df['Population (workers)'] * 100
df['Arts, entertainment, and recreation, and accommodation and food services'] = df['Arts, entertainment, and recreation, and accommodation and food services'] / df['Population (workers)'] * 100
df['Other'] = df['Other'] / df['Population (workers)'] * 100
df['Public Administration'] = df['Public Administration'] / df['Population (workers)'] * 100
df['Population (race)'] = df['Population (race)']
df['White'] = df['White'] / df['Population (race)'] * 100
df['Black'] = df['Black'] / df['Population (race)'] * 100
df['American/Alaskan Native'] = df['American/Alaskan Native'] / df['Population (race)'] * 100
df['Asian'] = df['Asian'] / df['Population (race)'] * 100
df['Hawaiian and Pacific Islander'] = df['Hawaiian and Pacific Islander'] / df['Population (race)'] * 100
df['Hispanic/Latino origin'] = df['Hispanic/Latino origin'] / df['Population (race)'] * 100
df['Utility gas'] = df['Utility gas'] / df['Heating fuel total'] * 100
df['Bottled or tank gas'] = df['Bottled or tank gas'] / df['Heating fuel total'] * 100
df['Electricity'] = df['Electricity'] / df['Heating fuel total'] * 100
df['Fuel oil, kerosene, etc.'] = df['Fuel oil, kerosene, etc.'] / df['Heating fuel total'] * 100
df['Coal'] = df['Coal'] / df['Heating fuel total'] * 100
df['Wood'] = df['Wood'] / df['Heating fuel total'] * 100
df['Solar'] = df['Solar'] / df['Heating fuel total'] * 100
df['Other fuel'] = df['Other fuel'] / df['Heating fuel total'] * 100
```
### Finally, put AQI and Census data together. The result needs some rows removed and further data cleaning. Export to csv.
```python
merged_df = pd.merge(df, fips_aqi_df, on='FIPS', how='outer')

merged_df.to_csv('Final_census_air_data.csv')
```
