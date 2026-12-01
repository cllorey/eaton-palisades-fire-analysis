# Visualizing the Extent and Social Dimensions of the 2025 Eaton and Palisades Fires

![AP Photo/Etienne Laurent](images/ap25007862800451p.jpg)
<p align="center">
  <a href="https://www.capradio.org/articles/2025/01/08/wildfires-latest-hundreds-of-thousands-without-power-as-wildfires-tear-across-california/">AP Photo/Etienne Laurent</a>
</p>

Water is dropped by helicopter on the advancing Palisades Fire in the Pacific Palisades neighborhood of Los Angeles, Tuesday, Jan. 7, 2025.

## About
This repository contains:
* a notebook `fire-scars.ipynb` visualizing the extent of the January 2025 Eaton and Palisades fires. After examining landsat and fire perimeter datasets, we create a false color image showing the extent, vegetation health, and burn severity of the scars.

* a notebook `social-dimensions.ipynb` examining whether or not the impacts of the fires were disproportionately felt based on variables from the Environmental Justice Index. 

* a combined notebook `fire-analysis.ipynb` where both analyses are combined for a blog post.

## Repository Structure

```
eaton-palisades-fire-analysis
├── notebooks
    ├── fire-analysis.ipynb
    ├── fire-scars.ipynb
    └── social-dimensions.ipynb
├── .gitignore
    ├── images
    └── data
└── README.md
```

## Data
Fire perimeter data was retrieved from the [official LA County site](https://data.lacounty.gov/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about) and used locally. Data files:
* `Eaton_Perimeter_20250121.shp`
* `Palisades_Perimieter_20250121.shp`

Landsat data collected after the fires (February 2025) was downloaded from the Microsoft Planetary Computer and clipped to an area surrounding the fire perimeters by the EDS 220 teaching team before being used locally. The specific file used in this exercise can be downloaded using [this link](https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP?usp=sharing). Data files:
* `landsat8-2025-02-23-palisades-eaton.nc`   

The Environmental Justice Index (EJI) is a national, place-based tool that measures the cumulative impacts of environmental burden on human health and health equity. It is produced by the Centers for Disease Control and Prevention (CDC) and the Agency for Toxic Substances and Disease Registry (ATSDR). 2024 EJI files were retrieved from [the CDC](https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html) and used locally. Data files: 
* `EJI_DATADICTIONARY_2024.csv`
* `EJI_2024_United_States.gdb`

## Authors
[Courtney Lorey](https://github.com/cllorey/cll214final), Bren School of Environmental Science & Management, University of California, Santa Barbara

## References

County of Los Angeles. (2025). *Palisades and Eaton Dissolved Fire Perimeters* [Data set]. LA County Open Data. Retrieved November 2026, from [https://data.lacounty.gov/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about](https://data.lacounty.gov/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about)

County of Los Angeles. (n.d.). *Data and recovery tools* [dataset]. LA County Recovers. Retrieved November 2026, from [https://recovery.lacounty.gov/data-recovery-tools/](https://recovery.lacounty.gov/data-recovery-tools/)

Microsoft Planetary Computer. (February 2025). *Landsat Collection 2 Level-2 atmospherically corrected surface reflectance data* [dataset]. Landsat Collection 2 Level-2. Retrieved November 2026, from [https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2))

Centers for Disease Control and Prevention and Agency for Toxic Substances and Disease Registry. (2024). *Environmental Justice Index*. [Dataset]. Retrieved December 2026, from: [https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html](https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html)
