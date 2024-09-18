## What does this do?
The software can be configured to calculate and report on policy and spatial indicators for healthy and sustainable cities in diverse contexts globally.   The core set of spatial indicators are calculated for point locations, a small area grid (e.g. 100m), and overall city estimates.  Optionally, indicators can also be calculated for custom areas, like administrative boundaries or specific neighbourhoods of interest. In addition CSV files containing indicators for area summaries and the overall city are also generated, omitting geometry.  Metadata and data dictionaries are generated to accompany the data, along with reports in multiple languages.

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

The resulting city-specific resources can be used to provide evidence to support policy makers and planners to strengthen urban policy, target interventions within cities, compare performance across cities, and when measured across time can be used to monitor progress towards achieving urban design goals for reducing inequities. Moreover, they provide a rich source of data for those advocating for disadvantaged and vulnerable community populations.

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

The software is designed to be used by local experts as part of multi-disciplinary teams participating in the [1000 Cities Challenge](https://www.healthysustainablecities.org/1000cities); but anyone (e.g. students, enthusiasts) can use the open source software.

## How long does it take to run the spatial analysis?
In general, collecting and configuration resources required for analysis along with the associated metadata and subsequent validation of analyses are the most time-intensive steps.   The time taken to run analyses for configured study regions will vary depending on city size and density of features, and the specification of the computer running analyses.  A minimum of 8GB of RAM is recommended; in general, the more RAM and processors available, the better.  It is possible that lower specification machines will be able to perform analyses of smaller urban regions.  The provided example city of Las Palmas de Gran Canaria should take about 8 minutes to run on a standard laptop, however some larger cities may take a number of hours to process.

## What if I get stuck?

### Check the log file
Sometimes things go wrong, and you might get a message advising you of this.  For example, an entry in the region configuration YAML might be missing a space after a colon character (for example, `:true` instead of `: true`) or a path to data may have a typographical error.  The nature of warnings will depend on how you are running the software.  However, if your configuration file has successfully been loaded and analysis has commenced, the most informative place to look is the text file log that can be found in the [data output](https://global-healthy-liveable-cities.github.io/software/#Data-output-folder) folder for your study region.  Open this file in a text editor and scroll to the end to find the point where things may have gone awry.

### Check configurations
If the data output folder for your study region hasn't been created or doesn't contain an analysis text log after attempting to run the [analysis](https://global-healthy-liveable-cities.github.io/software/#Analysis) workflow, it is likely that an error in your configuration file has prevented it being successfully loaded.  Check to see if an error was displayed, e.g. advising that configured data files could not be located at the paths specified.  Consider comparing your study region configuration with the provided example and see what might differ.  A small error could stop the file being successfully loaded, but in many cases there are clues given as to where to find and correct this.

Configuration files are easier to read and edit in a text editor that provides [syntax highlighting](https://en.wikipedia.org/wiki/Syntax_highlighting).  For example, you can view and edit the YAML files using the provided [Jupyter Lab](https://global-healthy-liveable-cities.github.io/software/#Jupyter-Lab) interface in your web browser.  Alternatively, there are software options such as [VS Code](https://code.visualstudio.com/) or [Notepad++](https://notepad-plus-plus.org/).

### Check for issues
Other users or the developers themselves may have come across the issue you are experiencing and posted a question or resolution for this on our software code repository.  You can browse, query or add a comment to open or closed issues [here](https://github.com/global-healthy-liveable-cities/global-indicators/issues).

### Report a bug, request a feature, or contribute to the project
Perhaps you have come across a use case or data format that we haven't considered or accounted for.  You can report a bug or make a feature request online [here](https://github.com/global-healthy-liveable-cities/global-indicators/issues/new/choose).   To ensure our community can help you, try to provide as much contextual detail as possible.  This can include copying text from your log file and configuration file(s) as appropriate; often the solutions will be found by understanding what is contained in these documents.  

Contributions are welcome! Some advice on doing this is found [here](https://opensource.guide/how-to-contribute/#how-to-submit-a-contribution).

### Drop a study region databaes and restart an analysis
If you have commenced an analysis but want to drop any existing results, for example if you have changed your study region configuration to address issues such as the above, you can do this using Python.  At the GHSCI command prompt, enter 'Python', and the following:

```
import ghsci
r = ghsci.Region('your_study_region_name')
r.drop()
```

If you have any connections to this region database active (for example, in Jupyter Lab or using QGIS or ArcGIS), close these.

You will be asked if you really want to do this and prompted to confirm.  

Once the database has been removed, you will still have to manually remove any files and folders in the study region folder at `process/data/_study_region_outputs/your_study_region_name`, or alternately, rename that folder (perhaps using the date at which it was current) as a back up.


