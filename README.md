# Urban heat around LA28 Olympic facilities

This repository houses the work completed by Rachel Miller for the EDS 220 Final Project on urban heat around Olympic facilities for the 2028 Summer Olympic and Paralympic Games in LA (LA28). 

The 2028 Summer Olympic and Paralympic Games will be hosted in Los Angeles, which experiences extreme high temperatures in the summer. As such, heat mitigation is a major concern for event organizers. The aim of this project is to create a bar plot and map to compare the temperature of the LA28 Olympic facilities with the average temperature in the LA urban area.

## Repository Organization
Below is a map of the files stored in this repository.

```{r}
urban_heat_la
└───README.md   
└─── urban_heat_la.ipynb
└───.gitignore
```

## Data Access
### 1.) Landsat Collection 2 Level-2 Surface Temperature
This dataset contains surface temperature data obtained from the Landsat satellite. These temperatures are measured using the thermal radiation coming off the top millimeter of surfaces. The dataset was accessed from the [Microsoft Planetary Computer STAC catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2).
### 2.) Los Angeles Urban Area
This vector dataset is comprised of urban area polygons from the [Census Bureau’s 2026 TIGER/Line shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341).
### 3.) LA28 Facilities
This is a CSV file containing 19 permanent, on-land LA28 competition facilities in the Los Angeles area and their approximate locations. This list was developed using the official LA28 venue list and venue statuses on Wikipedia. This was accessed from the [EDS220 Course Google Drive](https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP).

## References
Galaz García, C. (2025). EDS 220: Working with Environmental Datasets [Course website](https://meds-eds-220.github.io/MEDS-eds-220-course/). Master of Environmental Data Science, Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/

U.S. Geological Survey, “Landsat Collection 2 Level-2,” Microsoft Planetary Computer. 2026. doi: 10.5066/P9OGBGM6. Available: https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: Dec. 4, 2026]

U.S. Census Bureau, “TIGER/Line Shapefiles: 2020 Census Urban Areas (2026).” U.S. Census Bureau, 2026. Available: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html. [Accessed: Dec. 4, 2026]

LA28, “Venues,” LA28. 2026. Available: https://la28.org/en/games-plan/venues.html. [Accessed: Dec. 4, 2026]

Wikipedia contributors, “Venues of the 2028 Summer Olympics and Paralympics,” Wikipedia. 2026. Available: https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics. [Accessed: Dec. 4, 2026]


## Authors and Contributors
Author: [Rachel Miller](https://github.com/RachelMGitH)
Contributor: [Carmen Galaz García](https://github.com/carmengg)
