Additional detail on code and rationale

* Data sourced from Inside Airbnb. US only from February 2020. Taken at this point for the same reason the host segmentation used this point in time. It best approximates the pre-pandemic landscape. There's reason to believe the post-pandemic landscape will not be radically different whereas data from the ongoing pandemic may not have produced results that are relevant moving forward.

* Other pre-processing done included to reduce the window of reviews to the last 12 months. Knowing that the overall rating would be pulled in later influenced this decision since that is calculated on the previous 12 months. Therefore wanted reviews to be comparable. There were a handful of non-English reviews that I parsed out.

* Up front I didn't know whether to use Afinn or Bing lexicons for sentiment analysis so ran them both. Ultimately Afinn provided a more meaningful way to score reviews given everything else I wanted to do.

* For topic modeling, to be sure I was only capturing truly negative reviews threshold was set to -3. In the process of topic modeling decided that the listings were not homogenous enough for what I wanted to accomplish. To help with this, filtered on entire home/apt to remove shared spaces (and the specific complaints that come with them). Also removed Hawaii because of it's uniqueness and how it differs from other areas in the dataset. 

* Other tweaks were made in the tokenization and conversion to DTM such as stemming beds to bed, making a bigram replacement for check-in and check-out and removing other words that were common across many reviews and not specific to the kinds of complaints I was looking for. In general I found that stemming and lemmatizing over-generalized the topics to the point that too much specificity was lost.

* LDA tuning package was used (great package by the way) to land on 40 topics. Decided for presentation purposes this was too many so made a call to choose the most coherent ones. ended up with 17.

* In the process of exploring topics found it helpful to give them names based on the top 1 or 2 most frequent words and chart topics with ggplot2.

* lastly finalized the names and prepared charts for final presentation. 


 