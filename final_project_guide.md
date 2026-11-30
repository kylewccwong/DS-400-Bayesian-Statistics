# DS 400 Bayesian Statistics – Final Project Proposal
 
Kyle Wong
 
11/24
 
---
 
Fill this out before you start on your analysis. Write your answers under each question. A few sentences is fine for most of them. Be specific, though: "I'll look at flight loads" is too vague, but "I'll model the relationship between ticket price and available seats 2 days before departure" is better.
 
Download this file and add it to your DS400 Repository, then edit right in the github browser or in R Studio.
 
---
 
## 1. My research question
 
What do you want to find out? Phrase it as a question. Mention the place and time period if they are relevant.
 
<!-- Write your answer below this line -->
 
"Do donors in Aloha Harvest give more or fewer pounds per pickup the longer they've been donating?" We will use pickup data from June 2021-September 2026. We have data that reaches back to 2008, but the data only covers totals for the month until 2021, where it expands to daily data. 
 
---
 
## 2. The dataset(s) I will use to approach my research question
 
List each dataset and where it comes from (agency, website, link). Note the format (ex .csv)
 
<!-- Write your answer below this line -->
 
This pickup dataset was given to us from Aloha Harvest in csv format. It was cleaned and formatted nicely for us by Victoria. The dataset I am using covers extensive data including location of pickup, time of pickup, donor organization type and subtype, total poundage picked up. For my model I only plan on using pounds per pickup by donor and months since first pickup. I also filtered out route E data(volunteer pickups) and zero-pound pickups. 
 
---
 
## 3. The specific bayesian model I will use to answer my research question
 
What methods will you actually run? For example, bayesian logistic regression, naive bayes,  etc.
 
<!-- Write your answer below this line -->
 
 To analyze this data, I will utilize the Bayesian Hierarchical model. In our dataset, each row is a pickup grouped by donor. There will be a general pickup size based on distribution of all donors while each donor also has their own specific typical pickup size. I plan on using time passed since first pickup, donor type, and month of the year.
 
---
 
## 4. 3-5 peer-reviewed publications or news articles surrounding my research question
 
Give the link below. Add a sentence or two on why each source is relevant to your project.

https://docs.google.com/document/d/1RZQ6_ueG5fkllO_83uxHgyO_fEfhezoPUNZTWZxzHAU/edit?tab=t.0

OZ Harvest is the blueprint paper for much of our research with Aloha Harvest. It gave us different prediction modeling ideas and a good structure for methodology.
 
https://pmc.ncbi.nlm.nih.gov/articles/PMC10884234/
 
International Journal of Public Health: Bayesian hierarchical model

This paper tracked how often new food bank users in Quebec used food donations. There is a similar methodology when compared to my project as far as grouping.

https://par.nsf.gov/servlets/purl/10309852

An ensemble forecasting model for predicting contribution of food donors based on supply behavior

This paper found that food bank donors varied on a wide scale for how much they donated. They compared results by MAPE or mean absolute percentage error and found that clustering by donor behavior rather than by type produced much less error.








 
---
