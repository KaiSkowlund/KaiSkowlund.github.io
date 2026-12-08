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

## Project: Satellite Detection of Spruce Beetle Mortality in the San Juan Mountains, Colorado

### Background and Motivation

Since the early 200s, spruce beetles (Dendroctonus rufipennis) have killed Engelmann spruce across millions of acres of Colorado's subalpine forests. Previous research from CU Boulder links these outbreaks to drought conditions. Warm and dry conditions stress spruce trees and weaken their resistance to beetle outbreaks (Hart et al., 2014). Both summer drought and low winter snowpack helped spread this outbreak across the Southern Rocky Mountains (Hart et al., 2017).

The US Forest Service tracks outbreaks with yearly Aerial Detection Surveys (ADS), where observers in an aircraft sketch polygons around areas of dead trees. These surveys cover huge areas and have been conducted for decades. This technique has been popular in the past, but has some limitations: the polygons are hand drawn approximations, and only trees that are visibly dead, once they have changed color, are recorded. Satellite indices like NDVI are measured consistently and across the whole landscape. Investigating NDVI in areas where spruce beetle mortality is present, could help fill in gaps that the ADS misses. 

Growing up in the San Juan Mountains, I was no stranger to beetle-killed forests. I saw the increasingly grey forest along Wolf Creek Pass, and other areas deteriorating first hand. This fueled my interest in forest health and how remote sensing could be used to support land management decisions, so I wanted to test whether satellite data can detect the same mortality the USFS detects through ADS. 


### Research Question

Can MODIS NDVI detect the spruce beetle mortality mapped by USFS aerial surveys, and does the NDVI decline appear before or after aerial detection?

### Data

- **Spruce beetle mortality:** USDA Forest Service Insect and Disease Detection Survey (IDS), Region 2, all years. (1999 - 2023)
- **Vegetation:** MODIS NDVI (MOD13Q1, 250 m) for July 2000–2025, downloaded via NASA's AppEEARS API
- **Study area:** Divide Ranger District boundary, Rio Grande National Forest (USFS), about 4,090 km²

NDVI (Normalized Difference Vegetation Index) measures how green and photosynthetically active vegetation is, using red and near-infrared light. I used July data because that is when areas in my study area are greenest. In June, dead spruce trees would stick out the most from the rest of the forest. 


### Methods

- **Spruce beetle polygons:** loaded only spruce beetle mortality polygons from the USFS Region 2 geodatabase then clipped to the Divide Ranger District.
- **Annual NDVI:** stacked 78 MODIS images with a for loop and averaged them into one NDVI map per year from 2000 - 2025. 
- **First-detection groups:** for each survey year, I kept the newly mapped area, because some areas were remapped over time. Each group is labeled with the year spruce was first detected there. I used the 14 groups (2005 - 2018) that were at least 1 km^2, so I had enough NDVI data.
- **Control area:** the part of the district that never was mapped with spruce beetle mortality. Derived by subtracting all mapped areas from the district boundary.
- **Comparison to control:** for each group, calculated mean July NDVI every year, then subtracted the control's mean NDVI for the same year. This removes year-to-year changes that affect the whole district, like a dry summer. 
- **Pre-detection baseline:** forest in naturally greener than the mixed control area, so for each group I subtracted its average difference from the 5 years before it was mapped. A value of 0 means no change from pre detection. 
- **Years since detection:** re-labeled each year relative to when the group was first mapped (year 0 = first mapped, -5 = five years before detection, +15 = fifteen years after), then averaged all groups, with a ± 1 standard error band to show uncertainty. 


### Location and Timing of Spruce Beetle Outbreak 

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

From 2005 to 2018, about **1,560 km²** of the Divide Ranger District was newly mapped with spruce beetle mortality, roughly 40% of the district. New occurrences of mortality peaked in 2011 and 2012. The outbreak started along the southern edge of the district, and expanded outwards in all directions in about a decade. After 2018, very few new areas of beetle mortality were mapped, likely because all the spruce in the area had died. 

<figure style="width: 95vw; max-width: 1050px; position: relative; left: 50%; transform: translateX(-50%); text-align: center; margin-top: 20px; margin-bottom: 20px;">
  <embed
    type="text/html"
    src="/img/spruce_beetle_ads_map.html"
    width="720"
    height="510"
    style="border: 1px solid #ddd; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);"
  />
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 8px; color: #555;">
    Spruce beetle mortality polygons mapped each survey year. Use the slider to move through the years.
  </figcaption>
</figure>

### NDVI Change Before and After Areal Detection 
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

The x-axis shows  years since a stand was first mapped by the areal survey (year 0 = first mapped), and the y-axis shows how much July NDVI changed in those stands in comparison with control forest, relative to the 5 years before detection.

**Results**

- **Decline starts before detection:** NDVI in mapped stands begins to drop 1-5 years before the survey plane first maps them, reaching about -0.01 by year 0
- **Steepest drop in first 3 years:** NDVI fall at the highest rate right after detection, reaching about -0.03 by year 3, due to the trees turning grey and loosing needles.
- **No Recovery:** NDVI stays low and continues to decline, reaching about -0.04 by year 15. The forest show no signs of steady healing or regrowth of spruce trees. 

### Interpretation

**Meaning**

These results indicate that MODIS NDVI can track the same spruce beetle mortality as the US Forest Service. NDVI may also pick up changes in vegetation 1-5 years sooner than the aerial detection. Spruce trees attacked by beetles often keep their green needles for over a year before they fall off, or change colors. This makes the identifying exactly when trees are dying difficult from an aerial perspective, when dead trees and living ones look very similar. Identifying drops in NDVI could help inform the USFS or other agencies when and where to conduct aerial surveys, salvage logging, or plan fire mitigation efforts. The early decline could also partly come from gaps in the ADS as well. Due to the timing of flights, an area that wasn't flown in a year could be mapped later than when the trees actually died. 

**A Small Signal**

The NDVI changes were small, around -0.03 to -0.04. Each 250m pixel covers a relatively large area and mixes trees that are living and dead, along with other vegetation. Even at finer 30m resolution, Ye et al. (2021) found that spruce beetle mortality was only detectable when 55% of the pixel was covered by grey stage dead trees, roughly two years after infestation. At 250m MOTIS resolution, an area would need to have widespread mortality before notably changes a pixels greenness. 

### Limitations

- **Approximate survey data:** ADS polygons are hand-drawn by observers in aircraft, so their boundaries are approximate, and areas not flown in a given year may be mapped later than when the trees actually died.
- **Coarse pixels:** 250 m MODIS pixels mix dead spruce with living trees and other vegetation, which weakens the NDVI signal and hides small patches of mortality.
- **Mixed control area:** the control includes meadows, alpine areas, and other forest types, not only healthy spruce-fir forest. The pre-detection baseline accounts for this difference in greenness, but a spruce-fir mask (such as LANDFIRE vegetation type) would give a fairer comparison.
- **Fewer groups in later years:** recently mapped stands haven't had 15 years to track yet, so fewer groups contribute to the later years (14 at year 0, 6 at year 15). Results for years 10–15 are less certain.

### Next Steps

- **Higher-resolution imagery:** repeat the analysis with 30 m Landsat imagery to see mortality at the scale of individual stands
- **Climate connection:** compare the area newly mapped each year with summer temperature, drought, and snowpack to test whether outbreaks are impacted by warm and dry years
- **Mapping mortality with machine learning:** train a model (random forest) on NDVI trends to predict beetle-killed areas pixel by pixel, then check its accuracy against the ADS polygons.


**Data sources:**
- USDA Forest Service, Forest Health Protection. Insect and Disease Detection Survey (IDS) data, Region 2, all years. [https://www.fs.usda.gov/science-technology/data-tools-products/fhp-mapping-reporting/detection-surveys](https://www.fs.usda.gov/science-technology/data-tools-products/fhp-mapping-reporting/detection-surveys)
- Didan, K. (2021). *MODIS/Terra Vegetation Indices 16-Day L3 Global 250m SIN Grid V061* (MOD13Q1). NASA EOSDIS Land Processes DAAC. Accessed via AppEEARS: https://appeears.earthdatacloud.nasa.gov/
- USDA Forest Service. Ranger District Boundaries, Enterprise Data Warehouse.

**References:**

Hart, S. J., Veblen, T. T., Eisenhart, K. S., Jarvis, D., & Kulakowski, D. (2014). Drought induces spruce beetle (*Dendroctonus rufipennis*) outbreaks across northwestern Colorado. *Ecology*, 95(4), 930–939. [https://doi.org/10.1890/13-0230.1](https://doi.org/10.1890/13-0230.1)

Hart, S. J., Veblen, T. T., Schneider, D., & Molotch, N. P. (2017). Summer and winter drought drive the initiation and spread of spruce beetle outbreak. *Ecology*, 98(10), 2698–2707. [https://pubmed.ncbi.nlm.nih.gov/28752623/](https://pubmed.ncbi.nlm.nih.gov/28752623/)

Rodman, K. C., Andrus, R. A., Butkiewicz, C. L., Chapman, T. B., Gill, N. S., Harvey, B. J., Kulakowski, D., Tutland, N. J., Veblen, T. T., & Hart, S. J. (2021). Effects of bark beetle outbreaks on forest landscape pattern in the Southern Rocky Mountains, U.S.A. *Remote Sensing*, 13(6), 1089. [https://doi.org/10.3390/rs13061089](https://doi.org/10.3390/rs13061089)

Ye, S., Rogan, J., Zhu, Z., Hawbaker, T. J., Hart, S. J., Andrus, R. A., Meddens, A. J. H., Hicke, J. A., Eastman, J. R., & Kulakowski, D. (2021). Detecting subtle change from dense Landsat time series: Case studies of mountain pine beetle and spruce beetle disturbance. *Remote Sensing of Environment*, 263, 112560. [https://doi.org/10.1016/j.rse.2021.112560](https://doi.org/10.1016/j.rse.2021.112560)




