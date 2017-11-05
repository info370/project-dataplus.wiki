# Uncertainties

**Q1.To what extent does household income impact the decision for colleges to accept a student to the campus?**

- Does household income data come in the format we expected (dollars)?
- Does household income available in at least 4-5 years period?
- Based on available data, should the project focus 4-years universities or any colleges?
- The decision factors are different per college.
- Do private universities weigh household income differently than public universities?
- Can we accumulate household incomes for all 1st-year students and compare to the college's expense?

**Q2. Do restaurants in affluent areas get better reviews and rating?**

- Definition of socio-economic
- Defining "affluent" areas (borders, exact precisions)
- Do other factors such as price or social trends also impact a restaurant’s ratings?
- Are there available public APIs that provide us with restaurant reviews?
- Scale - worldly, or locally? Gentrified communities versus non-gentrified communities?


# Pilot Study Plans

**Q1. College Scores: To what extent does household income impact the decision for colleges to accept a student to the campus?**
- Prior to starting the pilot study, we searched for a database that would contain information both on student incomes as well as information on the type of college the student attends. This was achievable through obtaining an API from the US Department of Education website that has a subsection called "College Scorecard Data". Now with this API we will specifically query the different income data points available depending on the type of university to see if the type of university will impact the number of null values in our queries.


**Q2. Do restaurants in affluent areas get better reviews and rating?**
- To start out the pilot study, we needed to find publicly available APIs that would provide us with restaurant information. From our search, we were able to find use in Google Places API because Yelp no longer gives out their API key as they are now transitioning away from their old key. With the Google Places API, we are planning to query results to find restaurant locations, ratings, prices, and reviews in order in order to find a pattern between the prices of a restaurant, and the ratings that the restaurant receives. 

# Pilot Study Results

**Q1: College Scores**
- To fully understand all the data type in the API, we looked at their documentation and data dictionary. The data dictionary shows all the available data fields that we can extract from the API. Based on the documentation, the household income is an integer type, which means the data is the data type we are expecting. This answers the 1st uncertainty that we had.
- This database has over 1000 different subsections within it so at first we struggled in properly incorporating r code with the API to obtain the right data set. After combing through to look for relevant data categories we learned that the available student income information was for financial aids students only. Knowing that we looked through the data to learn that schools classified as graduate degrees and as certificate degrees didn't have any information pertaining to the income of its students. Based on this result, it's ideal to limit our data query to only colleges that reward degrees up to bachelor's degree. This helps us narrow down to only looking at 4-year universities, which answered our 3rd uncertainty.
- In addition, we also queried various years for the available data. The documentation reported that the latest update is in September 2017. We queried our search each year at 2013 to see how far back is the historical data. Since the HTTP GET request for 2013 is not status code 400, it shows that they do have the data available for the year. It looks like data starting from 2013 are available in the database, which means we should have at least 3-4 years worth of data for our project. To fully analyze the cleanliness of the dataset, we would have to loop over every school data set (which we can further explore if we choose to go along with the project). Hence, this would support the 2nd uncertainty that we have.
 

**Q2: Restaurant** 

- We found that R is unable to directly read data from API. Instead of directly using GET() function, we learned a new function fromJSON() and installed a new package called jsonlite. The fromJSON function flatten the data and make it readable for R. 
- This learning process of new package and functions helps us design our data science study on restaurants. We are able to read and find the result dataset of related restaurants by using the fromJSON() function, including: restaurants location, specific radius, name, opening status, types, rating and price levels. 