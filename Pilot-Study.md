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
- To start out pilot study, we needed to find publicly available APIs that would provide us with restaurant information. From our search, we were able to find use in Google Places API because Yelp no longer gives out their API key as they are now transitioning away from their old key. With the Google Places API, we are planning to query results to find restaurant locations, ratings, prices, and reviews in order in order to find a pattern between the prices of a restaurant, and the ratings that the restaurant receives. 

# Pilot Study Results

**Q1: College Scores**
- This database has over 1000 different subsections within it so at first we struggled in properly incorporating r code with the API to obtain the right data set. After combing through to look for relevant data categories we learnt that the available student income information was for financial aids students only. Knowing that, we looked through the data to learn that schools classified as graduate degrees and as certificate degrees didn't have any information pertaining to the income of its students.

**Q2: Restaurant** 

- We found that R is unable to directly read data from API. Instead of directly using GET() function, we learned a new function fromJSON() and installed a new package called jsonlite. The fromJSON function flatten the data and make it readable for R. 
- This learning process of new package and functions helps us design our data science study on restaurants. We are able to read and find the result dataset of related restaurants by using the fromJSON() function, including: restaurants location, specific radius, name, opening status, types, rating and price levels. 