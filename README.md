# Smart Crop & Climate Analytics Dashboard

## Project Overview
An interactive 2-page Power BI dashboard analyzing 
Indian crop production data from 1997 to 2014.

## Dataset
- Source: Indian Government Agricultural Records(Crop Production in India - Kaggle)
- Records: 246,091 rows
- Columns: State, District, Year, Season, Crop, Area, Production
- States: 33 | Crops: 124 | Seasons: 6

## Dashboard Pages
- Page 1: Smart Crop & Climate Analytics Dashboard
  (KPI Cards, Map, Trend Chart, Top 10 Crops, Slicers - Crop, Year, State)
- Page 2: Season-wise Crop Production Analysis
  (Donut Chart, Matrix Table, Line Chart, Clustered Bar Chart, Slicer - Season)

## Tools Used
- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- Microsoft Bing Maps

## Key Findings
- Coconut is India's highest produced crop (130bn)
- Kharif is the dominant season (1.40bn hectares)
- Production peaked in 2011-2012 at 14.3bn
- 33 states show regional variation in yield

## DAX Measures
- Total Production     = SUM(crop_production[Production])
- Total Area           = SUM(crop_production[Area])
- Total Crops          = DISTINCTCOUNT(crop_production[Crop])
- Yield per Hectare    = DIVIDE(SUM(Production), SUM(Area), 0)

## Result

![Page-1](Page-1.png)
![Page-2](Page-2.png)



