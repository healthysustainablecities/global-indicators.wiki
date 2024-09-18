# Global Healthy and Sustainable City Indicators wiki

**Calculating and reporting indicators for healthy and sustainable cities**     
The [Global Healthy and Sustainable City Indicators (GHSCI) software](https://github.com/global-healthy-liveable-cities/global-indicators) is designed to support participation in the Global Observatory of Healthy and Sustainable Cities' [1000 Cities Challenge](https://www.healthysustainablecities.org/1000cities/). The GHSCI software is an open-source tool for measuring, monitoring and reporting on policy and spatial indicators for healthy, sustainable cities worldwide using open or custom data.

**Getting started on the policy indicators**         
See [1. Getting Started – policy indicators](https://github.com/healthysustainablecities/global-indicators/wiki/1.-Getting-Started%E2%80%90-Policy-Indicators) for a full Getting Started guide

**Getting started on the spatial indicators**            
See [2. Getting Started – software installation](https://github.com/healthysustainablecities/global-indicators/wiki/2.-Getting-Started%E2%80%90-Software-Installation) for a full Getting Started guide

**Running an example analysis**     
See [3. Running Example](https://github.com/healthysustainablecities/global-indicators/wiki/3.-Running-Example) to run an example for Las Palmas in Spain

**Sensitivity analyses for boundary impact on spatial indicators**       
See [4. Advanced Features](https://github.com/healthysustainablecities/global-indicators/wiki/4.-Advanced-Features)

**Detailed setup and configuration guide**     
See [5. Detailed Setup](https://github.com/healthysustainablecities/global-indicators/wiki/5.-Detailed-Setup) for more details and data

**Useful links and resources**    
Access all relevant links and resources on [6. Useful Links and Resources](https://github.com/healthysustainablecities/global-indicators/wiki/6.-Useful-Links-and-Resources) for quick reference.

**Where to get help**         
This site includes instructions for using the GHSCI software and calculating the indicators. For further help or if you get stuck refer to [7. Frequently Asked Questions (FAQ)](https://github.com/healthysustainablecities/global-indicators/wiki/7.-Frequently-Asked-Questions-(FAQ)) and if you still have questions please contact [info@healthysustainablecities.org](mailto:info@healthysustainablecities.org)

## Overview
The [Global Healthy and Sustainable City Indicators (GHSCI, or global-indicators) software](https://github.com/global-healthy-liveable-cities/global-indicators) is an open-source tool for measuring, monitoring and reporting on policy and spatial urban indicators for healthy, sustainable cities worldwide using open or custom data. Designed to support participation in the Global Observatory of Healthy and Sustainable Cities' 1000 Cities Challenge, it can be run as code or as an app in your web browser.

The software can be configured to support comparisons within- and between-cities and across time, benchmarking, analysis and monitoring of local policies, tracking progress, and informing interventions towards achieving healthy, equitable and sustainable cities (Figure 1). It also supports generating resources including maps, figures and reports in multiple languages, so these can be made accessible for use by local communities and stakeholders as a source of evidence to advocate for change.

![image](https://github.com/global-healthy-liveable-cities/global-indicators/assets/12984626/6f7d9c8a-47b2-496f-983b-820f5e86d0b5)

*Figure 1. The GHSCI tool can be used to create and report on policy and spatial indicators for cities around the world from your web browser, or optionally as code, a Jupyter notebook, or from the command line*

[![image](https://github.com/user-attachments/assets/7a1149ec-cd40-480c-8f03-fee40db40397)](https://www.youtube.com/watch?v=RcDBi6Fb_RU "Global Healthy and Sustainable City Indicators open source software")

## What does this do?
The software can be configured to calculate and report on policy and spatial indicators for healthy and sustainable cities in diverse contexts globally. The core set of spatial indicators is calculated for point locations, a small area grid (e.g. 100m), and overall city estimates.  Optionally, indicators can also be calculated for custom areas, like administrative boundaries or specific neighbourhoods of interest. In addition CSV files containing indicators for area summaries and the overall city are also generated, omitting geometry.  Metadata and data dictionaries are generated to accompany the data, along with reports in multiple languages.

The default core set of spatial urban indicators calculated includes:

- Urban area in square kilometres
- Population density (persons per square kilometre)
- Street connectivity (intersections per square kilometre)
- Access to destinations within 500 meters:
    - a supermarket
    - a convenience store
    - a public transport stop (any; or optionally, regularly serviced)
    - a public open space (e.g. park or square; any, or larger than 1.5 hectares)
- A score for access to a range of daily living amenities
- A walkability index

The tool can also be used to summarise and visualise policy indicators data collected using the [1000 Cities challenge policy checklist tool](../resources/gohsc-policy-indicator-checklist.xlsx).

The resulting city-specific resources can be used to provide evidence to support policymakers and planners to strengthen urban policy, target interventions within cities, compare performance across cities, and when measured across time can be used to monitor progress towards achieving urban design goals for reducing inequities. Moreover, they provide a rich source of data for those advocating for disadvantaged and vulnerable community populations.

Generated outputs include:

  - Summary of configuration parameters used for analysis (.yml file)
  - Processing log detailing the analyses undertaken (.txt file)
  - Geopackage of indicator results and spatial features including points and areas of interest and pedestrian network (.gpkg)
  - CSV files for indicator results (.csv)
  - Data dictionaries (.csv and .xlsx files)
  - ISO19115 metadata (.xml and .yml files)
  - Analysis report (pdf)
  - Policy and spatial indicator report, optionally in multiple languages (.pdf)
  - Figures and maps, optionally in multiple languages (.jpg)

The software is designed to be used by local experts as part of multi-disciplinary teams participating in the [1000 Cities Challenge](https://www.healthysustainablecities.org/1000cities); but anyone (e.g. students, enthusiasts) can use the open-source software.
