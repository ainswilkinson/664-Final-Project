# Data Manipulation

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

#SciPy
import numpy as np
import scipy
from scipy import stats
```

### Extra library, making categorical variables, and variable list for functions
```python
from time import sleep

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
 'Car, Truck, Van',
 'Public Transportation',
 'Walk',
 'Bike',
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
 'White',
 'Black',
 'American/Alaskan Native',
 'Asian',
 'Hawaiian and Pacific Islander',
 'HispanicLatino origin',
 'Heating fuel total',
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

<img width="550" height="550" alt="screenshot" src="PNG-images/OLS model results.png" />

```python
mod = smf.ols(formula= 'Q("Average AQI") ~ Q("Manufacturing") + Q("Wholesale trade") + Q("Utility gas") + Q("Coal")', data=data)
res = mod.fit()
print(res.summary())
```
