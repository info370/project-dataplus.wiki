# Pilot Study Plans

Q1. College Scores: To what extent does household income impact the decision for colleges to accept a student to the campus?
* Prior to starting the pilot study, we searched for a database that would contain information both on 


Q2. Do restaurants in affluent areas get better reviews and rating?
- To start out pilot study, we needed to find publicly available APIs that would provide us with restaurant information.From our search, we were able to find use in Google Places API because Yelp no longer gives out their API key as they are now transitioning away from their old key. With the Google Places API, we are planning to query results to find restaurant locations, ratings, prices, and reviews in order in order to find a pattern between the prices of a restaurant, and the ratings that the restaurant receives. 

# Pilot Study Results

Q1: College Scores


Q2: Restaurant 

We found that R is unable to directly read data from API. Instead of directly using GET() function, we learned a new function fromJSON() and installed a new package called jsonlite. The fromJSON function flatten the data and make it readable for R. 
This learning process of new package and functions helps us design our data science study on restaurants. We are able to read and find the result dataset of related restaurants by using the fromJSON() function, including: restaurants location, specific radius, name, opening status, types, rating and price levels. 