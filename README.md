# Air Quality in Indian Cities, 2015 to 2020

I did the "National Air Quality" project in my Coding Ninjas data analysis course, but the course only gives a small sample of the data. I wanted to see what happens on the full dataset, so I redid it from scratch and went further: more cities, more years, and a closer look at the lockdown period.

Everything is in one Google Colab notebook: [open it here](https://colab.research.google.com/drive/1an8MQhSv47k6BdAy0Do00rllqUgPfR3z?usp=sharing)

Tools: Python (pandas, numpy, matplotlib, seaborn) and Google Colab. I used online Excel for a quick look at the raw file.

## What I wanted to find out

- Which cities have the worst air, and which have the best?
- Which pollutants matter most for AQI?
- How much does the season change things?
- Has air quality improved over the years?
- Did the 2020 lockdown actually make a difference?

## The data

The data is "Air Quality Data in India (2015-2020)" from Kaggle, which comes from CPCB readings. I used the `city_day.csv` file: 29,531 daily rows for 26 cities, running from January 2015 to the end of June 2020. It has PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, O3, Benzene, Toluene, Xylene, AQI and AQI_Bucket.

Heads up if you compare with the course material: the bucket label in the data is "Moderate", while the course document calls it "Moderately polluted".

## Cleaning the data

This took most of my time, and it changed my results more than any chart did, so I'm writing it down in detail.

- **Missing AQI.** About 16% of rows have no AQI. I didn't fill these in. An AQI I made up would look like a real measurement, so I only used rows that have one.
- **Cities with partial data.** Mumbai has no AQI at all before 2018. Bhopal, Chandigarh, Coimbatore, Shillong and Guwahati only cover a few months of the year. My first city ranking included them, and then the heatmap showed the problem: a city with only Sept-Dec data looks much worse than it really is, because those are the polluted months. I took them out of the rankings and only compared cities with all 12 months in 2018-2019.
- **Sparse columns.** Xylene is 61% empty, and Toluene, Benzene and NH3 are also patchy. I left them out of the main analysis.
- **Small gaps.** For PM2.5, NO2, NOx, SO2 and O3 I filled gaps of up to 3 days, city by city. I didn't use one overall average, because that would mix Delhi's levels into other cities.
- **Ahmedabad.** This was the strangest part. Its CO column is identical to its NO column in 1,317 rows, which can't be real. On top of that, 412 of its AQI values are above 500 (the max on the official scale), and they don't match its own PM2.5, NO2 and SO2 readings. I couldn't trust its AQI, so I left Ahmedabad out of every AQI analysis.
- **AQI above 500.** 543 rows go over 500 (the highest is 2,049). Outside Ahmedabad they look like real bad days, so I kept them for counting Severe days, but used a capped version (max 500) for averages.
- **2020.** The data stops in June, so I never compared 2020 with a full year.

## What I found

**Delhi, Patna, Lucknow and Gurugram are the worst.** Their average AQI over 2018-2019 is roughly 240, 226, 218 and 213, all in the "Poor" range. At the other end are Thiruvananthapuram (about 80), Bengaluru (about 89) and Hyderabad (about 96).

![City ranking](charts/01_city_ranking.png)

**About half the year is bad air in those four cities.** Delhi has 57.4% of days rated Poor or worse, Lucknow 52.3%, Gurugram 49.6% and Patna 48.5%. Hyderabad has 0.0%, and Bengaluru and Thiruvananthapuram have 0.3% each.

![AQI bucket mix](charts/04_bucket_mix.png)

**Winter is the problem.** In the north, AQI jumps from about November to January and drops in the monsoon. Patna averages around 384 in January and around 95 in July. The south stays low all year.

![Seasonal heatmap](charts/02_seasonal_heatmap.png)

**Things seem to be improving, with a caution.** To avoid the half-year problem in 2020, I compared only January to June of each year. On that basis Delhi, Patna, Lucknow and Gurugram all came down between 2017 and 2019. I can't say how much of this is real and how much comes from changes in which stations were reporting.

![January to June trend](charts/03_trend_jan_jun.png)

**It's mostly particles.** AQI follows PM10 (0.90) and PM2.5 (0.89) much more closely than the gases: NOx 0.49, NO2 0.45, CO 0.30, SO2 0.24, O3 0.23. Some of that is because AQI is set by whichever pollutant is worst on the day, but particulate matter is clearly what pushes it up most of the time.

![Correlation](charts/06_correlation.png)

**The lockdown effect is real in some cities, not all.** AQI was already falling before the lockdown, so just comparing 2019 and 2020 would overstate it. Instead, for each city I took the change during the lockdown window (25 March to 30 June) and subtracted the change in the weeks before it (1 January to 24 March). To see what normal variation looks like, I ran the same calculation on 2018 vs 2019, a year with no lockdown. That gave numbers from about -13 to +27.

Seven cities fell outside that range in 2020: Amritsar, Gurugram, Delhi, Lucknow, Mumbai, Jaipur and Bengaluru (all dropped by 20 points or more beyond their earlier trend). The other eight cities, including Hyderabad, Chennai, Kolkata and Patna, stayed within normal variation. I left out cities without enough days in each window (Jorapokhar, Brajrajnagar, Guwahati and Coimbatore).

![Lockdown comparison](charts/05_lockdown_extra_drop.png)

This fits with the lockdown having an effect in those seven cities, but I can't prove it. I don't have weather data, and the two windows fall in different seasons.

## What I'd suggest

1. Focus on October to January in Delhi, Patna, Lucknow and Gurugram, because that's when AQI is three to four times the monsoon level.
2. Look at particulate sources first (dust, burning, vehicles, construction), since PM tracks AQI so closely.
3. The cities that improved most in lockdown suggest traffic and industry matter, so controls on those are worth looking at.
4. The data itself needs a look. Ahmedabad's readings and the gaps for Mumbai and a few smaller cities should be checked at the source.

## What this analysis can't tell you

- Ahmedabad is left out because its numbers don't add up.
- Cities without a full year of data aren't in the rankings.
- 2020 is only half a year.
- There's no weather data, so rainfall, wind and temperature effects are mixed in with the lockdown result.
- The "normal variation" check uses just one year.
- Averages depend on which stations were reporting at the time.

## Files

```
README.md
National_Air_Quality_Case_Study.ipynb
data/city_day_clean.csv
charts/   (the six PNGs used above)
```

The raw `city_day.csv` isn't in this repo. You can get it from the Kaggle dataset.

## Running it

Open the notebook in Colab, upload `city_day.csv` (or mount Drive and change the path in the first cell), and run the cells in order.

## What I'd do next

- Add weather data to separate the weather effect from the lockdown
- Add CPCB data from 2020 onward
- Map the stations using `stations.csv`
- Try forecasting AQI for one city with Prophet or ARIMA

---

Pratham Buddhadev | [LinkedIn](ADD-LINK) | [GitHub](ADD-LINK)
