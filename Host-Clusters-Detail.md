Additional detail on code and rationale

* Max Listings: The data contained multiple variables for number of listings. host_total_listing_count and host_listing_count come from the host profile on Airbnb, calculated_host_listings is calculated by Inside Airbnb from scraped data. the count presented by Airbnb could be 0 and the count calculated by Inside Airbnb differed from the Airbnb count (usually lower) but was always > 0. Acknowledging the Inside Airbnb count was limited to the data available, and that if a host had a listing in the data set, their listing count couldn't be 0, I set the max of these three values as the listing count.

* Days Occupied Estimate: Assuming guests stay on average three nights, the greater of three nights and the average minimum nights over the next 12 months was taken as an estimate for days occupied per stay.

* Host Response Rate and Acceptance Rate: These metrics are measured on a rolling window and may be missing if the host was recently inactive or didn't meet a minimum threshold for computation. Assuming those are the primary reasons for missing data, it was treated as missing a random and missing values were imputed for the purpose of running k-means.

* Occupancy estimate: Assuming only 50% of guests leave a review, doubling the number of reviews in last 12 months = number of stays. number of stays * Days Occupied Estimate / 365 = occupancy rate. Note this was capped at 70% in line with industry standards.

*   
