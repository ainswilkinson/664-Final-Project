# Data Manipulation and Results

The research asked whether there were certain variables that have a profound impact on air quality nationwide. The variables measured against average air quality per county were median income, primary modes of transportation to get to work, proportions of different industries, racial makeup and prevalence of various household fuel sources. 

#### Population, Income and Modes of Transportation
Population and income both had a slight positive correlation with air quality, which is logical in the context that areas with higher populations and higher median incomes are the larger cities which often experience poorer air quality due to the density of homes and transit. The transportation variables such as car/truck, public transportation, bike, etc. showed little correlation with air quality. The trend line for biking and walking showed a negative correlation with air particulates but the data was not robust enough to make a definitive claim. 

#### Industry and Race
The various industries included in the Census data showed little correlation to increased air particulate matter except for 'manufacturing' which had a moderate correlation coefficient of 0.31. Chart is included below. Racial demographics showed no correlation to air quality but had unintended correlative value with income data when coloring the scatterplots by income bracket. 

#### Household Fuel Sources
The variables under this category, particularly those of 'utility gas' and 'electricity' showed the clearest correlation with air quality, with utility gas correlating to increased air particulate matter and electricity the inverse. The graphs for these two variables are largely inverse of each other because these are the two most widely used fuel sources for households in the US. They also showed an interesting relationship to income group, where we see lower income counties using more electricity and vice verse for utility gas. Solar energy showed a drastic negative correlation with particulate matter, which could logically be expected, but the measurements for household solar usage were extremely limited as it does not yet have very widespread implementation and therefore does not have much statistical significance. Utility gas, electricity and solar energy charts are shown below. 

#### Disclaimers about the Data
The variability in county size made the collection of air quality data overly generalized to a broader area and may include air sampling sites that were not actually within the county. Air quality sample sites are clustered around more populous areas, particularly the East and West coast, while more rural areas lack in the infrastructure to get fully comprehensive data. 





### Libraries
```python
# Pandas and import data
import pandas as pd

data = pd.read_csv('cleaned_Final_census_air_data.csv')

# Plotly
import plotly.express as px

# Statsmodels
import statsmodels.api as sm
import statsmodels.formula.api as smf

# SciPy
import numpy as np
import scipy
from scipy import stats

# Time
from time import sleep
```

### Making categorical variables and variable list for functions
```python
data['Income Group'] = pd.cut(
    data['Median Income'], 
    bins=[0, 55000, 85000, float('inf')], 
    labels=['Lower', 'Middle', 'Higher']
)

data['County Size'] = pd.cut(
    data['Total Population'], 
    bins=[0, 30000, 170000, float('inf')], 
    labels=[1, 2, 3]
)

# Variable list for loops
variables = ['Total Population',
 'Median Income',
    # mode of transportation taken primarily to get to work
 'Car, Truck, Van',
 'Public Transportation',
 'Walk',
 'Bike',
    # percentage of employment in given industries
 'Agriculture, forestry, fishing and hunting, and mining',
 'Construction',
 'Manufacturing',
 'Wholesale trade',
 'Retail trade',
 'Transportation and warehousing, and utilities',
 'Information',
 'Finance and insurance, and real estate, and rental and leasing',
 'Professional, scientific, and management, and administrative, and waste management services',
 'Educational services, and health care and social assistance',
 'Arts, entertainment, and recreation, and accommodation and food services',
 'Other',
 'Public Administration',
    # racial makeup of county
 'White',
 'Black',
 'American/Alaskan Native',
 'Asian',
 'Hawaiian and Pacific Islander',
 'HispanicLatino origin',
    # percentage of households using given fuel source
 'Utility gas',
 'Bottled or tank gas',
 'Electricity',
 'Fuel oil, kerosene, etc.',
 'Coal',
 'Wood',
 'Solar']
```

### Scatterplots for each variable against AQI with trendlines
Each graph represents the variable (X) and the average AQI of each county with a trend line. The variables besides Total Population and Median Income are in percentage format.

<img width="400" height="300" alt="screenshot" src="PNG-images/Total Population.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Median Income.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Manufacturing.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Utility gas.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Electricity.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Solar.png" />

```python
for i in variables:
    x = data[i]
    fig = px.scatter(data, x=x, y="Average AQI", trendline = 'ols', trendline_color_override="red")
    fig.show()
    fig.write_image(f"{i}.png")  # to save chart as PNG if wanted
    sleep(1)
```

### Scatterplots for each variable against AQI, colored by income group 
Each graph represents the variable (X) and the average AQI per county with each county colored by its relative categorical income group. 

<img width="400" height="300" alt="screenshot" src="PNG-images/Total Population_income.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Car, Truck, Van_income.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Manufacturing_income.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Utility gas_income.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Electricity_income.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Solar_income.png" />

```python
for i in variables:
    x = data[i]
    fig = px.scatter(data, x=x, y="Average AQI", color = "Income Group")
    fig.show()
    sleep(1)
```

### Scatterplots for each variable against AQI, colored by county size
Each graph represents the variable (X) and the average AQI per county with each county colored by its relative categorical population size (Small = 1 (green), Medium = 2 (blue), Large = 3 (red)).

<img width="400" height="300" alt="screenshot" src="PNG-images/Public Transportation_countysize.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Median Income_countysize.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Manufacturing_countysize.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Utility gas_countysize.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Electricity_countysize.png" /> <img width="400" height="300" alt="screenshot" src="PNG-images/Solar_countysize.png" />

```python
for i in variables:
    x = data[i]
    fig = px.scatter(data, x=x, y="Average AQI", color = "County Size")
    fig.show()
    sleep(1)
```

### Regression calculations for each variable against AQI
Example results of variables with substantial correlation.

<img width="430" height="497" alt="screenshot" src="PNG-images/regression results screenshot.png" />

```python
for i in variables:
    x = data[i]
    y = data['Average AQI']
    res = scipy.stats.linregress(x, y, nan_policy='omit')
    print(f"Variable: {i}\nSlope: {res.slope:.2f}, Intercept: {res.intercept:.2f}, R-squared: {res.rvalue**2:.2f}, P-value: {res.pvalue:.4f}\n\n")
```

### Linear regression model of variables with highest correlation to AQI, indicating contribution to worse air quality

<img width="600" height="480" alt="screenshot" src="PNG-images/OLS model results.png" />

```python
mod = smf.ols(formula= 'Q("Average AQI") ~ Q("Manufacturing") + Q("Wholesale trade") + Q("Utility gas") + Q("Coal")', data=data)
res = mod.fit()
print(res.summary())
```
