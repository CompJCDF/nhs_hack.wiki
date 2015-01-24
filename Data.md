## Requirements

For each data source...

* What features in the data do we want to visualise?
* What are the geographic features -- counties? wards? locations?
* How is the geographic information coded -- are they health board IDs? county names? etc. We need to make this easy to combine with the map data we have.


## Data Sources

### Life Expectancy

Stats Wales Life Expectancy by Local Authority and gender
https://statswales.wales.gov.uk/Catalogue/Health-and-Social-Care/Life-Expectancy/LifeExpectancy-by-LocalAuthority-Gender

Guardian article from db: http://www.theguardian.com/news/datablog/2011/jun/08/life-expectancy-uk-data-health

`data/raw/life expectancy/life_exp_la_gender.csv`


### Demographics and Population

Stats Wales National level population estimages
https://statswales.wales.gov.uk/Catalogue/Population-and-Migration/Population/Estimates/NationalLevelPopulationEstimates-by-Year-Gender-UKCountry

`data/raw/population data/`


### Health Board Spending

Stats Wales Spending by local health board by year
https://statswales.wales.gov.uk/Catalogue/Health-and-Social-Care/Health-Finance/NHS-Programme-Budget/NHSExpenditure-by-BudgetCategory-Year

`data/raw/spending by lhb/`


### Winter Mortality

ONS Excess Winter Mortality
http://www.ons.gov.uk/ons/publications/re-reference-tables.html?edition=tcm%3A77-326925

`data/raw/winter mortality/`


### Ambulance Waiting Times

Time spent in NHS Wales accident and emergency departments.

`data/raw/ambulance`


### Abortion

Abortion Data. Age, time of gestation, repeat abortion.

Guardian article : http://www.theguardian.com/news/datablog/2011/may/24/abortion-statistics-england-wales

`data/raw/abortion`