# Revised Project Proposal



## Project Description

In 2011, a Harvard student, Michael Luca, did an [economic research study](http://www.hbs.edu/faculty/Pages/item.aspx?num=41233) on the impact of online consumer reviews, especially reviews from Yelp.com, on restaurant demand. Luca analyzed reviews from Yelp.com along with restaurant data from the Washington State Department of Revenue. In his findings, Luca noted a causation that our group found shockingly interesting. He mentioned, “a one-star increase in Yelp rating leads to a 5-9 percent increase in revenue”. This shows an apparent correlation between Yelp online reviews and consumer demand. In addition, Luca went on to state that, “[this] effect is driven by independent restaurants; ratings do not affect restaurants with chain affiliation”. His second findings demonstrate a strong impact of Yelp reviews on small business owners. With this, it led us to ask ourselves, is the public aware of an unintentional bias that Yelp has put among consumers and restaurants? Our group is interested in exploring the underlying social impact of Yelp reviews on restaurants in Seattle. By further validating Yelp’s social impact, we would be able to yield other demographic factors, such as median household income in various Seattle neighborhoods, crime rate, and etc., to uncover the causation within these correlations done by Michael Luca. With the social impact of Yelp restaurant reviews, how can the Seattle OED correct the public bias of restaurants in Seattle neighborhoods?    

The goal of our project is to inform the Seattle Office of Economic Development city officials about the social impact of Yelp reviews on restaurants in Seattle neighborhoods. We are From our goal, we are trying to uncover different issues around this. Specifically, we ask, with the social impact of Yelp restaurants in Seattle neighborhoods? With our decision, what we are trying to inform to the Office of Economic Development is to change how they decide to allocate their public fundings. With the information we have, we hope to be able to change allocations of their fundings to improve and increase security quality of neighborhoods with potentially higher crime rates, Improving community parks and centers for families, cleaner and safer streets which will help to improve the community in a variety of ways, like expanding bike lanes and filling dangerous potholes and such. One of the problems we have assumed to be a risk and trying to find the legitimacy of is that there could be a possible correlation between neighborhood crime rate towards biased ratings and reviews to less affluent areas. We chose to base our decision context around OED city officials in order to raise awareness on the issues of economic disparity among less funded community along different census tracts. With this, it will provide an opportunity for business owners to be more successful without the social impact of Yelp bias. 

The Seattle Office of Economic Development will be the one making the decision if or if not they want to (1) allocate public fundings to neighborhoods to improve community’s standards, and (2) where those public fundings will be going to. Our goal is to inform them about how the social influence of Yelp can impact the success of a restaurant and the OED will be the one to make the decisions if they need to take initiative to improve local or small restaurants.

We’ll be using data from a variety of sources in order support our research decision. We’ll be working with the U.S Census tract data through the data.gov page and narrowing it down to the Seattle area. The data we’ll be collecting is the latest census data taken in 2010 in order to get census tract boundaries and median household income to compare with the yelp data we will obtain. We’ll also be using the seattle.gov data which uses the U.S. census data of 2014 and CoStar data to find data on retail rent and compare that with both the median household income and yelp data. 

To obtain the restaurant data, we will be using the Yelp API found on their website using Yelp graph QL. Meanwhile, we will define the scope of data and filter data to only restaurants within Seattle. With this API and necessary information, we can extract information on Seattle restaurants in different areas and also extract their ratings and reviews. Specifically, we will mainly target to obtain the following information of each restaurant: total total number of ratings, different level of ratings ranging from 1-5 stars, the amount of reviews each restaurant has received, the type of the restaurants and the price range, which is represented by dollar sign. By cross referencing the Seattle data and Yelp restaurant information, we’ll be able to find out the different socioeconomic status of different areas in Seattle and thus analyze if there’s correlation between the restaurant reviews and ratings, and its neighborhood's socioeconomic status. By identifying the possible correlation, we will be better assist the Seattle OED correct the public bias of restaurants in Seattle neighborhoods and thus help new business owners successfully establish their restaurants with less bias. 


Yelp API may not able to yield a full directory of restaurants in Seattle area. A way to mitigate this risk is to cross-references the list of restaurants from Yelp API with the list from Google Maps API. With an annual recurring revenue of [90 billion dollars](https://www.marketwatch.com/investing/stock/goog/financials), Google may have a better resource to compile a bigger directory of restaurants. Using the Google Maps API, we would be to query all restaurants within the longitude and latitude of Seattle census tract. At this current state, we do not know the sources would have a fuller directory of all restaurants in greater Seattle area nor do we know whether Google Maps API provide a better list than Yelp API. However, by doing so will answer the uncertainty that we have. The underlying concept of getting a greater directory of restaurants is to explore whether restaurants in the non-affluent area have social media/Yelp presence or not. If they do not have any presence, it may mean that restaurants in the non-affluent area may be prone to the inability of reaching to mass audience compared to restaurants that are on Yelp presence. 


## Technical Description

The goal of our project is to inform the Seattle Office of Economic Development about the social impact that Yelp has on restaurants in Seattle neighborhoods. We want to understand how external factors can affect, not only the stigma of the community but the reviews and ratings on Yelp. First, we will use existing data from the US census bureau and Seattle.gov to give background information about the socioeconomic status of a community, such as the median household income, and the average cost per square feet it takes to rent retail space in Seattle by zip code. This information will give us background information of its appropriate neighborhoods in Seattle like the cost of living. Second, we will aggregate data from Yelp about restaurant’s reviews and ratings based on their neighborhoods. This neighborhood's borders will be determined by the US census bureau since the data exist and a lot of current Seattle data are already split up by their borders definition. Lastly, we will begin to analyze trends and any correlations that comes out of mapping the different neighborhoods. For example, we want to investigate deeper into the data in order to see any patterns in Yelp’s restaurants average ratings and the background information. From there, we are able to add in other variables such as City of Seattle’s demographics or crime rates and understand any particular patterns that the Seattle’s OED would want to be concern about if that does affect Yelp’s reviews. 

The final project will be a Shiny app. Since Shiny is a web application framework, we are able to create a more interactive, dynamic display of our findings. It will increase the user experience and it will be able to create a bigger opportunity for the audience to view the data in multiple perspectives, versus a static HTML page. In addition, Shiny allows us to publish our apps online which will make displaying our final product easier. Using maps to be able to map our data points onto the City of Seattle will give the city official a better understanding of the research and can visualize where public fundings can be allocated to improve the local community and businesses in the neighborhood.
In terms of challenge, the challenge of this project includes obtaining census data of the socio-economic of communities. There are many ways to define socio-economics so we will be using the median household income as a starting indicator. This leads to our last challenge, which is that using the restaurant’s location and knowing which communities the restaurant is a part of. Although we already defined the borders, using the exact location with its latitude and longitude to determine its appropriate neighborhood will be difficult.

## Logistics

1. Gather Data (Complete By the end of Week 6 - 11/12/2017) Sopheak & Sohrab
    * Demographics data:
      * Download household income data from data.seattle.gov
      * Filtered data to only neighborhood within Seattle  using Census Tract instead of Zip Code(not by county)
      * Clean and format the data in R using Data Cleaning Techniques
    * Restaurant data:
      * Yelp
        * Using Yelp graph QL obtain needed data on
        * Define the scope of data (fields) 
        * Filtered data to only Restaurants within Seattle (not by county)
        * Clean and format the data in R using Data Cleaning Techniques
      * Google Maps API
        * Using Google Maps API, gather a list of all restaurants that would be considered in Seattle areas
        * Benchmark the list with Yelp directories and add restaurant to directory as necessary
2. Analyze Data & Create Shiny App Skeleton (Complete by end of week 7 - 11/19/2017)  Benny & Eugenia & Cee
    * Clean one poor area subset and one affluent area subset first to pilot our analysis
    * Mutate data set within R 
    * Look for correlating trends through plotting
    * Fit data set into our own metrics
    * Make a Basic version of each:
      * Header
      * SideBar 
      * Body
3. Complete Shiny App Skeleton & Apply Data into Shiny App appropriately (Complete by end of week 8 - 11/26/2017) Everyone
    * Update the following with data:
      * Header
        * Dynamic Content
        * Possible drop down menus
        * Possible notification system
      * SideBar
        * Create inputs within the side 
      * Body
        * Adding Dynamic plots to show trends
4. Finish presentation & Add Final touches on Shiny App (Complete by end of week 9 - 12/03/2017) Everyone
     * Check to see if the plots match the ones from step 2. 
     * Finish PPT
     * Allot proper amount of speaking time during presentation to each team member



Risk(s):

**Correlation doesn’t Necessarily mean Causation:**
   * Any potential correlation that we find with the affluence of a neighborhood and with the yelp reviews left on the restaurant doesn’t guarantee that it is a causation. To mediate this, we will be looking at the crime rates of neighbourhoods using the Seattle Census Tract to see if they have an impact on the ratings and to see if they correlate with the median income of a neighbourhood. If the crime rate correlates with the median income of a neighbourhood but not with the ratings of a restaurant, we can more confidently state that the affluence of a neighbourhood impacts the yelp reviews left on the restaurant.
 
**Uneven reviews sample size from Yelp GraphQL:**
  * There is a high chance that we will encounter restaurants that have a large amount of reviews while others may have such a small amount of reviews. For example, a 4.5 rated restaurant with over 100 reviews is a more accurate representation of the restaurant quality than a 4.7 rated restaurant with only 5 reviews. To help balance the uneven distribution of the reviews, instead of using average rating as the main indicator of quality, we would split all associated reviews of each restaurant into rating buckets (1-5 star) and the bucket with the highest amount would be the main indicator of the restaurants. Essentially, we would consider mode as a better data computation than median. In addition, to help validate the credibility of review, we will be considering the number of reviews in comparison to the number of ratings. For example, ratings with higher number of reviews should weigh more than the ones with less.

**Non Yelp-associated restaurant may be missing from the Yelp GraphQL:**
  * It is a possibility that there are restaurants within Seattle area that are not associated with Yelp, meaning they do not have a presence on Yelp platform or choose to be on a different rating and review platform. This may be an issue such as that affluent restaurants may have a lot more presence on the internet, hence, the directory of restaurants in affluent areas may be more accurate than those who are not in the affluent areas. To take that into consideration, we will be looking at various platforms that may have a bigger directory than Yelp, for example, Google Maps. We can use Google Maps API has a benchmark and see whether there is a higher number of restaurants to complete the Seattle restaurant list. 
