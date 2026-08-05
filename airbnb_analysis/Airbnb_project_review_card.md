# Airbnb Project Review Card

## Project Goal
- This project aims to analyze the distribution of prices by room type and neighborhood

## Tools Used
- pandas
- matplotlib
- Python

## What Analysis I Did
- ~~I get basic information by using head() to get the first five lines of the dataset, and info() to get the information of each columns in the dataset~~
- ~~I first cleaned the price column and explored the overall distribution, then compared listing prices by room type and neighborhood.~~
- ~~make data is able to calculate by replace "$"and "," in the price column by using replace() and regex = true~~
- ~~using describe() to get the basic calculated outcomes of the price columns(count,mean,std,min,max...)~~
- ~~filter the price over 500 to exclude the high-price place~~
- ~~use pandas to draw the histplot of price ~~
- ~~using matplotlib.pyplot to write the xlabel and ylabel and title of the plot and use savefig()to save the picture of the plot, and use plot show to show user the picture of the plot~~
- ~~use groupby to group room-type column so that we can see the calculating outcome of each room-type.~~
- ~~use boxplot to see the price distribution by room type~~
- ~~use groupby and barplot and mean() to see price distribution by neighborhood~~

revised version
- Cleaned the price column
- Explored overall price distribution
- Compared price over room types
- Compared price over neighborhood
- (I actually didn't examine the effect of high-price outliers)


## Key Findings
- Most listings are concentrated in the lower price range
- Entire home/apt tends to be more expensive than private rooms and shared rooms
- Some neighborhoods show higher average price than others

## What I learned
- Data cleaning is necessary before analysis
- Chart type should match the variable type
- Outlier handling can change how the distribution looks
- Group by helps compare categories effectively

## What I can improve next time
~~if i didn't filter the price column, the outcome data maybe more object and usable~~
- Explain more clearly why I filtered the high-price listings
- Compare the results before and after filtering outliers
- Ask clear analysis questions
- Improve the interpretation of charts