# Artifact

Click [here](https://info370.github.io/project-dataplus/) for our final artifact.

# Technical Description

Using the data we gathered from yelp and U.S. census data, we had to tweak the original data we used and expand our restaurant scope search in Seattle. 

## Data Scraping

To retrieve data from Yelp, we ran a script to scrape off restaurants and food establishments in Seattle. We were able to retrieve approximately 3000 restaurants and food establishments within the boundary of Seattle. Each restaurant includes its name, address, review count, and rating. We were interested in retrieving all the content of reviews for restaurants unfortunately, Yelp API freemium option limited to only have 3 reviews. Upon retrieving the list, we ran another script to get the restaurant census block code (FIPS) from the FCC data API. Using the restaurants' latitude and longitude, we were able to trace to the FCC database and receive the FIPS code of the specifying pairs of latitude and longitude. Each restaurant has a census tract attached to it. From there, we crossed reference with data from the U.S. census to gain the socio-economic via the restaurant census tract. At the end, we had a list of restaurants along with census information such as median household income, income per capita, and Gini index of inequality. The full list of restaurants included a number of restaurants that didn’t have enough information. Some restaurants did not have any rating and price level. In addition, when crossed reference with census data, there were a number of restaurants that did not lie within the boundary of Seattle, according to Seattle census tract. The process of cleaning and filtering dropped the number of restaurants from approximately 3000 to 1800 restaurants. 

## Features and Regression Model Selection

Initially, we started off by choosing 5 feature selections, which included census median household income, census income per capita, census Gini index of inequality, price and review counts, and outcome variable as the Yelp rating. The U.S. census data was already fairly clean data to work with, consisted mainly of merging data together in order to include more features.  

Then we ran three different regression models, using linear regression, SVM and generalized additive model using splines in order to compare the root-mean-square error and mean absolute error to find the smallest number, as it represents the lowest residuals. Based on the comparison, we found that SVM would be the best regression model that can help us make the decision. 

By filtering the data into 3 categories (high SES, middle SES, low SES), we left with only two predictor variables. Therefore, we decided to add an additional variable, which is the King County health inspection data. This variable could help us better adjust the subjectivity of our data and look at the model more holistically. 

## Regression Model Training

In our regression model, we split the proportion into an 80 / 20 split on both the high SES and low SES datasets. Firstly, we used 80% of the data from the high SES as our training data, and 20% of the data from the low SES as our testing data. By comparing the residuals, we found out that there’s a normal split of low SES data points on both sides of the residual line of the predictive model of high SES. This situation indicates that the predictive model of high SES areas doesn’t create an overestimation or underestimation of the actual data. Similarly, we used 80% of the data from the low SES as our training data, and 20% of the data from the high SES as our testing data. By comparing the residuals, we found out that there is approximately 63% of the high SES data ends above of the residual line of the predictive model of low SES line and approximately 37% ends below the residual line. This situation indicates that the predictive model of low SES areas underestimated the actual data. Based on the current work, we can infer that the in low SES areas, 63% of the Yelp ratings create an underestimation of the actual rating of restaurants in those areas. 
 
