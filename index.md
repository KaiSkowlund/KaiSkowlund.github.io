# Undergraduate Univerity of Colorado Boulder
<div style="text-align: center;">
  <img 
    src="/img/nz.jpg" 
    alt="Mt. Cook!" 
    width="60%" 
    style="background-color: #fff; 
    padding: 8px; 
    border: 1px 
    solid #ddd; 
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);"
  />
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 8px; color: #555;">
    Me at Mt. Cook during my study aboard in New Zealand. 
  </figcaption>

</div>


    
## Contact Information:

- KaiSkowlund@colorado.edu

- [LinkedIn](https://www.linkedin.com/in/kai-skowlund-0a5158358/)

- [GitHub](https://github.com/KaiSkowlund)

- [Instagram](https://www.instagram.com/kai.skowlund/)


## About Me!
I am a fourth-year Geography student at CU Boulder specializing in spatial analysis, remote sensing, and geospatial programming. My work focuses on turning complex geographic data into actionable insights through Python-based automation, machine learning, and modern GIS workflows. I am actively seeking internship and entry-level opportunities with federal agencies, environmental consulting firms, and organizations where spatial thinking drives real decisions.

I'm originally from Durango, Colorado and moved out to Boulder in 2022 to begin my Undergraduate program. I'm an avid outdoorsman, in my freetime you can find me enjoying some fly fishing, kayaking, climbing, or possibly hiking up the next 14er on the bucket list!

I'm excited to improve my python skills in GIS applications in this Earth Data Science course. I'm specifically interested in satellite imagery classification using learning algorithms, as well as creating maps related to resource management. Recently, I have become very interested in forestry and wildfire vulnerability approaches, so I'm hoping to pick up some skills to make me more efficient those type of projects.
Id like to find out how the skills I learn in this course will complement my other skills using GIS software and analyzing imagery. I'm looking to bridge the gap between using the manual tools in ArcGIS Pro and more efficient open source python tools, and the ArcPy module itself in ArcGIS Pro.  

Id like to answer questions about wildfire vulnerability in the Front Range. I'm very interested in mapping and predicting areas of high fuel concentration or optimal conditions for wildfire ignition,  in areas where structure has a high risk of being impacted. After the Marshal Fire in Dec. 2021, and seeing the costly impact on the Superior/Broomfield area, I have been very interested in mitigation and risk management efforts people can take into the future. 


## Map of CU Boulder
<figure style="text-align: center;">
  <embed 
    type="text/html" 
    src="img/boulder.html" 
    width="100%" 
    height="500px" 
    style="border: 1px solid #ddd; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"
  />
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 8px; color: #555;">
    CU Boulder has been my home and place of study for the last 4 years. It is very meaningful to me and my work!
  </figcaption>
</figure>


## Project: Climate Change in Durango, Colorado

Since I grew up in Durango, I analyzed how temperatures in the area have changed over the past century. I used daily temperature records from NOAA's Global Historical Climatology Network for the **Fort Lewis** weather station (USC00053016), located about 11 miles west of Durango. I calculated each day's average temperature from its maximum and minimum, converted it to Celsius, and then averaged the daily values by year.

### Annual Mean Temperature

<figure style="text-align: center;">
  <img
    src="/img/DGO_ann_mean_temp.png"
    alt="Annual mean temperature at Fort Lewis, CO"
    width="90%"
    style="background-color: #fff; padding: 8px; border: 1px solid #ddd; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"
  />
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 8px; color: #555;">
    Annual mean temperature (°C) at the Fort Lewis station, averaged from daily temperature records.
  </figcaption>
</figure>

Averaging by year removes the seasonal cycle and makes long-term changes easier to see. Temperatures still vary a lot from one year to the next, but the overall level has shifted upward over time. Gaps and sudden jumps in the line come from years when the station didn't report data, or reported only part of the year. To keep these incomplete years from skewing the results, I excluded them from the trend analysis below.

### Long-Term Warming Trend

<figure style="text-align: center;">
  <img
    src="/img/Lin_reg_plot.png"
    alt="Annual mean temperature trend at Fort Lewis, CO"
    width="90%"
    style="background-color: #fff; padding: 8px; border: 1px solid #ddd; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"
  />
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 8px; color: #555;">
    Annual mean temperature (°C) with an ordinary least squares (OLS) line of best fit.
  </figcaption>
</figure>

The line of best fit shows an average warming rate of about **0.0141 °C per year**, or roughly **1.41 °C (2.5 °F) per century**. Temperatures in the Durango area have clearly risen over the period of record. This closely matches statewide trends: Colorado has warmed about 2.5 °F since the early 1900s. (Frankson et al., 2022).

Warmer temperatures matter a lot for southwest Colorado. They mean less snowpack, earlier runoff in the Animas River, and drier conditions that raise wildfire risk. The topography and vegetation conditions in southwest Colorado are excellent wildfire fuel. Less moisture in the areas and higher temperatures have led to increased risk in fire frequency and severity.  

**Data source:** NOAA National Centers for Environmental Information, Global Historical Climatology Network – Daily, station USC00053016 (Fort Lewis, CO).

**Reference:** Frankson, R., Kunkel, K. E., Stevens, L. E., Easterling, D. R., Umphlett, N. A., Stiles, C. J., Schumacher, R., & Goble, P. E. (2022). *Colorado state climate summary 2022* (NOAA Technical Report NESDIS 150-CO). NOAA/NESDIS. [https://statesummaries.ncics.org/chapter/co/](https://statesummaries.ncics.org/chapter/co/)


## Project: Tracking Broad-tailed Hummingbird Migration Across the West

The Broad-tailed Hummingbird (*Selasphorus platycercus*) is a common humminbird in Colorado summers. Males make a unique sound which is commonly heard in meadows in areas abundant with wildflowers. These birds weigh about as much as a nickel, and they migrate each year between wintering grounds in the highlands of Mexico and Guatemala and breeding grounds in the mountains of the West, including Colorado and Wyoming (Olson, 2002). In spring they move north, they reach southern Arizona in late February to early March, Colorado by late April to early May, and the northern edge of their range in Idaho by mid-May. By August they are heading back to Mexico (Olson, 2002).

I chose this species because it connects directly to where I grew up and live. Its breeding habitat is the montane willow, aspen, and spruce-fir country of the Colorado Rockies. I wanted to see whether community-collected observations could reconstruct this migration on a map.


### Hummingbirds Follow the Mountains North in Spring and Retreat to Mexico by Fall

<figure style="width: 95vw; max-width: 1050px; position: relative; left: 50%; transform: translateX(-50%); text-align: center; margin-top: 20px; margin-bottom: 20px;">
  <embed
    type="text/html"
    src="/img/broad_tailed_hummingbird_migration.html"
    width="100%"
    height="800px"
    style="border: 1px solid #ddd; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"
  />
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 8px; color: #555;">
    Relative occurrence of Broad-tailed Hummingbirds by ecoregion in 2023, normalized for sampling effort by month and ecoregion. Use the slider to move through the year; brighter colors mean more observations than usual for that place and month. Data: GBIF.
  </figcaption>
</figure>





**Winter (December–February):** Observations are concentrated in the Mexican highlands, matching the known wintering range. 

**Spring (March–May):** Observations begin to move north. Arizona and New Mexico ecoregions light up first, and Colorado and Utah follow by late April and May.  

**Summer (June–August):** Observations peak in the forests of the Southern Rockies, the Wasatch and Uinta Mountains, and the Great Basin. This is the breeding range, where females begin to nest in vegetation.  

**Fall (September–November):** Observairons drop out of the northern ecoregions and moves back toward Mexico. 

### A Race Against the Wildflowers

Broad-tailed Hummingbirds time their arrival in the Rockies to the first spring flowers. Climate change is pulling those flowers earlier. Near Crested Butte, Colorado, glacier lilies now bloom about 17 days earlier than in the 1970s, but hummingbird arrival hasn't kept pace. The gap between the first bird and the first bloom has shrunk by 13 days, and if the trend continues, hummingbirds could miss the first flowers entirely within about two decades (McKinney et al., 2012; ScienceDaily, 2012). Repeating this map over several years could show whether their spring arrival in Colorado is shifting to keep up.

This is the phenological mismatch I looked at in the Veery work. A map like this one, repeated over several years, could show whether the timing of the spring push into Colorado is shifting.

### Limitations

- **Sampling bias remains.** Normalizing helps, but community science still underrepresents remote areas. Mexico's highland wintering grounds likely have far fewer observers than the Colorado Front Range or southern Arizona, so the winter signal is probably weaker than the true number of birds.
- **One year of data.** 2023 is a single snapshot. Weather in any one year can shift migration timing, so detecting a trend would need multiple years.
- **Ecoregions are coarse.** Broad-tailed Hummingbirds also move up and down in elevation within a single ecoregion, and that movement can't be seen at this scale.

**Data sources:** GBIF.org (2023) GBIF Occurrence Download, *Selasphorus platycercus*


**References:**

Beck, J., Böller, M., Erhardt, A., & Schwanghart, W. (2014). Spatial bias in the GBIF database and its effect on modeling species' geographic distributions. *Ecological Informatics*, 19, 10–15. [https://doi.org/10.1016/j.ecoinf.2013.11.002](https://doi.org/10.1016/j.ecoinf.2013.11.002)

Dinerstein, E., Olson, D., Joshi, A., Vynne, C., Burgess, N. D., et al. (2017). An ecoregion-based approach to protecting half the terrestrial realm. *BioScience*, 67(6), 534–545. [https://doi.org/10.1093/biosci/bix014](https://doi.org/10.1093/biosci/bix014)

McKinney, A. M., CaraDonna, P. J., Inouye, D. W., Barr, B., Bertelsen, C. D., & Waser, N. M. (2012). Asynchronous changes in phenology of migrating Broad-tailed Hummingbirds and their early-season nectar resources. *Ecology*, 93(9), 1987–1993. [https://doi.org/10.1890/12-0255.1](https://doi.org/10.1890/12-0255.1)

Olson, E. (2002). *Selasphorus platycercus* (broad-tailed hummingbird). Animal Diversity Web. [https://animaldiversity.org/accounts/Selasphorus_platycercus/](https://animaldiversity.org/accounts/Selasphorus_platycercus/)

ScienceDaily. (2012, June 1). Hummingbirds' 22-million-year-old history of remarkable change is far from complete. [https://www.sciencedaily.com/releases/2012/06/120601231752.htm](https://www.sciencedaily.com/releases/2012/06/120601231752.htm)




---

## Vegetation Recovery After the 416 Fire

### Research Question

How did vegetation greenness change inside the 2018 416 Fire burn scar north of Durango, Colorado, and how quickly did it recover compared with the surrounding unburned landscape?

The 416 Fire started on June 1, 2018, about 10 miles north of Durango in the San Juan National Forest. It burned roughly 54,000 acres before it was contained on July 31, 2018. Having grown up in Durango, I wanted to see how the forest has been recovering and the vegetation changes that have happened since 2018.  

### Data and Methods

- **Vegetation:** MODIS NDVI (250 m) for July 2015–2021, downloaded via NASA's AppEEARS API 
- **Fire boundary:** 416 Fire perimeter from the National Interagency Fire Center (NIFC) InterAgencyFirePerimeterHistory dataset

NDVI (Normalized Difference Vegetation Index) measures how green and photosynthetically active vegetation is, using red and near-infrared light. I used July data because that is when vegetation in the San Juans is at its peak.

I compared mean July NDVI before the fire (2015–2017) with after the fire (2019–2021), leaving out 2018 because the fire was burning during that July. To distinguish the effect of the fire from year-to-year weather, I also compared NDVI inside the fire perimeter with the unburned land outside.

### Change in July NDVI, Before vs. After the Fire

<embed type="text/html" src="img/416_ndvi_change_map.html" width="900" height="750">

This map shows the change in mean July NDVI from before the fire (2015–2017) to after it (2019–2021). Pink areas lost greenness and green areas gained it. The black outline is the 2018 fire perimeter. The largest losses are concentrated inside the perimeter, while the surrounding landscape's vegetation changed much less. This indicates the decline in vegetation is realated to the burn, rather than a regional dry period, or other factors. 

### NDVI Inside vs. Outside the Burn Scar Over Time

<embed type="text/html" src="img/416_ndvi_difference_timeseries.html" width="700" height="450">

This plot shows mean July NDVI inside the fire perimeter minus mean July NDVI outside it, for each year from 2015 to 2021. Before the fire, the burn area was consistently greener than its surroundings (about +0.05 to +0.08). In 2018, mean July NDVI inside the perimeter dropped by about a third (0.8 to 0.5), and the difference fell to about -0.17. Over the next three years the gap narrowed, and by 2021 the burned area was almost even with its surroundings.

### Interpretation

The quick rebound in NDVI most likely reflects grasses, shrubs, and aspen trees filling in the burn scar, not necessarily a recovered forest. Vegetation that bounces back quickly, would have a positive impact on NDVI.  NDVI measures greenness, not tree cover, and mature conifer forest takes decades to grow back. The 416 burn area is green again, but it will take a long period of time before the forest is restored. 

**Limitations:** MODIS pixels are 250m, so many of the pixels near the boundary of the burn scar mix burned and unburned ground. A higher resolution NDVI, from a higher resolution satellite, such as Landsat or Sentinel 2 could provide a NDVI with resolutions between 10m and 30m, which would be more accurate in distinguishing the area inside and outside the burn scar. A longer time series could also give a clearer picture of changes in vegetation. 

### Sources

- Didan, K. (2021). *MODIS/Terra Vegetation Indices 16-Day L3 Global 250m SIN Grid V061* (MOD13Q1). NASA EOSDIS Land Processes DAAC. Accessed via AppEEARS: https://appeears.earthdatacloud.nasa.gov/
- National Interagency Fire Center. *InterAgencyFirePerimeterHistory All Years View*. https://data-nifc.opendata.arcgis.com/

  
---

## Project: Can Satellites See the Spruce Beetle Outbreak?

### Background and Motivation

[2–3 sentences: the spruce beetle outbreak in Colorado's subalpine forests since the early 2000s; drought as the trigger (Hart et al., 2014; Hart et al., 2017).]

[2–3 sentences: how the USFS tracks it with yearly Aerial Detection Surveys (ADS) — hand-drawn polygons from aircraft, useful but coarse; why satellites could help fill the gaps.]

[1–2 sentences: why you chose this — the San Juans / southwest Colorado connection, interest in forest health and remote sensing.]

### Research Question

Can MODIS NDVI detect the spruce beetle mortality mapped by USFS aerial surveys, and does the NDVI decline appear before or after aerial detection?

### Data

- **Spruce beetle mortality:** USDA Forest Service Insect and Disease Detection Survey (IDS), Region 2, all years. [# polygons, years 1999–2023]
- **Vegetation:** MODIS NDVI (MOD13Q1, 250 m) for July 2000–2025, downloaded via NASA's AppEEARS API
- **Study area:** Divide Ranger District boundary, Rio Grande National Forest (USFS), about 4,090 km²

[1 sentence on what NDVI measures and why July — can reuse wording style from the 416 post.]

### Methods

[Short paragraph or bullets:]
- [First-detection groups: for each survey year, kept only the area mapped for the first time]
- [Control area: forest in the district never mapped with spruce beetle]
- [Compared NDVI in each group to the control each year, relative to the 5 years before detection]
- [Lined up all groups by "years since first detection" and averaged them (14 groups, 2005–2018)]

The code for this project is available on [GitHub](https://github.com/KaiSkowlund/spruce-beetle-ndvi).

### Where and When the Outbreak Spread

<figure style="text-align: center;">
  <img
    src="/img/fig1_first_detection.png"
    alt="Spruce beetle mortality by first year mapped, Divide Ranger District"
    width="90%"
    style="background-color: #fff; padding: 8px; border: 1px solid #ddd; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"
  />
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 8px; color: #555;">
    Colors indicate the year spruce beetle mortality was first detected by USFS aerial surveys. Light blue areas were never mapped and serve as the control. Data: USFS Insect and Disease Detection Survey.
  </figcaption>
</figure>

[2–3 sentences: ~1,560 km² newly mapped 2005–2018 (~38% of the district), peaking 2011–2012; started in the south and spread north and west over about a decade.]

<figure style="width: 95vw; max-width: 1050px; position: relative; left: 50%; transform: translateX(-50%); text-align: center; margin-top: 20px; margin-bottom: 20px;">
  <embed
    type="text/html"
    src="/img/spruce_beetle_ads_map.html"
    width="100%"
    height="700px"
    style="border: 1px solid #ddd; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"
  />
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 8px; color: #555;">
    Spruce beetle mortality polygons mapped each survey year. Use the slider to move through the years.
  </figcaption>
</figure>

### NDVI Drops Before the Survey Plane Sees It

<figure style="text-align: center;">
  <img
    src="/img/fig2_ndvi_years_since_detection.png"
    alt="July NDVI change by years since first aerial detection"
    width="90%"
    style="background-color: #fff; padding: 8px; border: 1px solid #ddd; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"
  />
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 8px; color: #555;">
    July NDVI change in spruce beetle–mapped stands relative to never-mapped forest, averaged across 14 first-detection groups. Year 0 is the year a stand was first mapped. The shaded band is ± 1 standard error.
  </figcaption>
</figure>

[How to read it: 1 sentence on axes.]

[Results, 3 points: decline starts 1–2 years before detection (~−0.01 at year 0); steepest drop in first 3 years (~−0.03); no recovery, ~−0.04 by year 15.]

### Interpretation

[Meaning: satellites track the mortality and may catch it early — connects to the hard-to-see "green attack" stage; dead spruce can stay green for 1–3 years. Possible use as an early warning for where to fly surveys or plan fire-risk work.]

[Why the signal is small: 250 m pixels mix dead and living trees; Ye et al. (2021) found Landsat detects spruce beetle once ~55% of a pixel is gray-stage dead trees.]

[Connect to Rodman et al. (2021): Landsat time series have mapped beetle mortality across the Southern Rockies at 30 m.]

### Limitations

- [ADS polygons are hand-drawn from aircraft, so boundaries and dates are approximate]
- [250 m MODIS pixels mix dead and living trees]
- [Control area includes meadow and alpine land, not only healthy spruce-fir]
- [Fewer groups in later years (14 at year 0, 6 at year 15) make years 10–15 less certain]

### Next Steps

- [30 m Landsat imagery to resolve individual stands]
- [Test whether outbreak spread follows warm, dry years (Hart et al., 2017)]
- [Train a model to map mortality pixel by pixel and validate it with ADS]

**Data sources:**
- USDA Forest Service, Forest Health Protection. Insect and Disease Detection Survey (IDS) data, Region 2, all years. [https://www.fs.usda.gov/science-technology/data-tools-products/fhp-mapping-reporting/detection-surveys](https://www.fs.usda.gov/science-technology/data-tools-products/fhp-mapping-reporting/detection-surveys)
- Didan, K. (2021). *MODIS/Terra Vegetation Indices 16-Day L3 Global 250m SIN Grid V061* (MOD13Q1). NASA EOSDIS Land Processes DAAC. Accessed via AppEEARS: https://appeears.earthdatacloud.nasa.gov/
- USDA Forest Service. Ranger District Boundaries, Enterprise Data Warehouse.

**References:**

Hart, S. J., Veblen, T. T., Eisenhart, K. S., Jarvis, D., & Kulakowski, D. (2014). Drought induces spruce beetle (*Dendroctonus rufipennis*) outbreaks across northwestern Colorado. *Ecology*. [add volume/pages + DOI from Google Scholar]

Hart, S. J., Veblen, T. T., Schneider, D., & Molotch, N. P. (2017). Summer and winter drought drive the initiation and spread of spruce beetle outbreak. *Ecology*, 98(10), 2698–2707. [add DOI from Google Scholar]

Rodman, K. C., Andrus, R. A., Butkiewicz, C. L., Chapman, T. B., Gill, N. S., Harvey, B. J., Kulakowski, D., Tutland, N. J., Veblen, T. T., & Hart, S. J. (2021). Effects of bark beetle outbreaks on forest landscape pattern in the Southern Rocky Mountains, U.S.A. *Remote Sensing*, 13(6), 1089. [https://doi.org/10.3390/rs13061089](https://doi.org/10.3390/rs13061089)

Ye, S., Rogan, J., Zhu, Z., Hawbaker, T. J., Hart, S. J., Andrus, R. A., Meddens, A. J. H., Hicke, J. A., Eastman, J. R., & Kulakowski, D. (2021). Detecting subtle change from dense Landsat time series: Case studies of mountain pine beetle and spruce beetle disturbance. *Remote Sensing of Environment*, 263, 112560. [https://doi.org/10.1016/j.rse.2021.112560](https://doi.org/10.1016/j.rse.2021.112560)




