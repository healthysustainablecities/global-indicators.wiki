# How to set up and get started

Installation and usage of the software are currently detailed on our software website at https://healthysustainablecities.github.io/software/

We have prepared a list of [frequently asked questions](Frequently-Asked-Questions-(FAQ)) to help users get started with analysis.

## Usage in brief

The Global Healthy and Sustainable Cities Indicators (GHSCI) tool can be run in a web browser or as Python code (e.g. in Jupyter Lab).  Once the software environment has been retrieved and is running, analysis for a particular city proceeds in four steps:

1. [Configure](./#Configuration) study regions
2. Perform region [analysis](./#Analysis)
3. [Generate](./#Generate) resources
4. [Compare](./#Compare) results (e.g. impact of hypothetical scenarios and sensitivity analyses, benchmarking between cities or regions of interest, monitoring change across time)

A fully configured example study region is provided along with data for users to familiarise themselves with the workflow and the possibilities of the generated resources.  The instructions below will describe how to perform the analysis, and how to access, run and modify the provided example Jupyter notebook to perform analyses for your own study regions.

## Software set up

- Download and unzip the [GHSCI software](https://github.com/healthysustainablecities/global-indicators/archive/refs/heads/main.zip) to a desired project directory on your computer
- Install and run [Docker Desktop](https://docs.docker.com/desktop/) according to the guidelines for your operating system of choice
- Run the GHSCI software by opening the project directory where you extracted the software using a command line interface (e.g.  [Terminal](https://aka.ms/terminal) on Windows, [Terminal](https://support.apple.com/en-au/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/mac) on MacOS, or [Bash](https://www.gnu.org/software/bash/) on Linux):
  - on Windows open the folder in Terminal or cmd.exe and enter '.\global-indicators.bat'
  - on MacOS/Linux in bash, enter 'bash ./global-indicators.sh'
    - Linux users may need to prefix this with 'sudo' for elevated permissions when launching Docker containers (read more [here](https://docs.docker.com/engine/install/linux-postinstall))

This will retrieve the computational environment and launch the Global Healthy and Sustainable City Indicators (GHSCI) software, along with a PostGIS spatial database that is used for processing and data management.  Once launched, instructions will be displayed (Figure 2).

![image](https://github.com/healthysustainablecities/global-indicators/assets/12984626/5192ad35-9418-4527-8e55-0316dec5bc62)

*Figure 2. With Docker Desktop installed and running, run the global-indicators command to initialise the software environment and view usage instructions*

# Running the software
The software can be used to configure study regions, conduct analysis, generate resources and compare results in four ways, depending on preference:

## Web app
- To launch the app in your web browser, type `ghsci` and open the displayed URL in your web browser

## Jupyter Lab
- To use a [Jupyter](https://jupyter.org/) Notebook, type `lab`, open the displayed URL in your web browser and double click to select the example notebook `example.ipynb` from the left-hand side browser pane

## Command line
- The basic shortcut commands `configure`, `analysis`, `generate` and `compare` can be run at the commandline in conjunction with a codename referring to your study region

## Python
- Optionally, the process can be run in Python, for example:

```{python}
import ghsci
# set a codename for your city; here is the codename for the provided example
codename = 'example_ES_Las_Palmas_2023'

# Initialise configuration file for your region
r = ghsci.Region(codename)

# Now, you need to source and download data, documenting metadata and file paths in the configuration file generated in the process/configuration/regions directory
# Once that is completed, you can proceed:
r.analysis()
r.generate()

# if you've analysed and generated results for other study regions, you can compare the main results
r.compare('another_previously_processed_codename')

# if for some reason you want to drop the database for your study region to start again:
r.drop()

# You will be asked if you really want to do this!  It requires entering "ghscic" to confirm
# This doesn't remove any generated files or folders - you'll have to remove those yourself, if you want to.
```
# Example analysis
An example region fully configured with downloaded data has been provided for Las Palmas de Gran Canaria in Spain with a target year of 2023.  See the file `process/configuration/regions/example_ES_Las_Palmas_2023.yml` to view configured settings and paths to data provided for this example city.  This section will demonstrate how to perform an analysis of this region, using the GHSCI graphical user interface app in your web browser.  The same example has also been provided as a Jupyter notebook (`example.ipynb`), that may be selected and opened from within [Jupyter Lab](./#Jupyter-Lab).

From the launched software prompt, type `ghsci` to start the web app and click the displayed link to open a web browser at http://localhost:8080.

## Configuration
The Global Healthy and Sustainable City Indicators app opens to a tab for selecting or creating a new study region (Figure 3).  We can see that the city of Las Palmas de Gran Canaria, Spain has been `Configured` but hasn't yet had analysis perormed or resources generated.   Once two configured regions have had their resources generated, they can be compared.  Additionally, the results of a completed [policy checklist](https://healthysustainablecities.github.io/indicators/#Policy-indicator-analysis) can be summarised and queried.

![image](https://github.com/healthysustainablecities/global-indicators/assets/12984626/530f53fa-5989-48bf-8904-031faccb2225)
*Figure 3. Create, search and view summary details for your study regions using the GHSCI web app interface before performing analysis, generating resources, running comparisons, or querying the results of a policy audit.*

## Analysis
To run the example, click to select 'example_ES_Las_Palmas_2023' in the table, head to the `Analysis` tab and click the button.  While analysis is being conducted, progress will be summarised in the terminal.  This may take a few minutes to complete (Figure 4).

![image](https://github.com/healthysustainablecities/global-indicators/assets/12984626/ab5d2e51-4f94-459b-8fa4-212b46720373)
*Figure 4. Performing analysis and generating resources will run code in the terminal window; view the outputs of these steps as they run to receive more information on what to do next.*

Once completed, if you return to the 'Study regions' tab the study region summary will have the `Analysed` check box ticked and if you click to select the example in the table it will display the configured study region boundary on the map (Figure 5).

![image](https://github.com/healthysustainablecities/global-indicators/assets/12984626/0d65bfb4-dcb8-4b9f-833e-cda12893034e)
*Figure 5. The study region boundary can be visualised on a map.*

Click the study region to view a popup summary of the core set of indicators calculated (spatial distribution data will be generated shortly, and directions for producing an interactive map are provided in the example Jupyter notebook).

## Generate
To generate the range of resources listed above, with the example city selected navigate to the `Generate` tab and click the `Generate resources` button.  A series of outputs generated will be reported in the terminal window (Figure 6), and can be located in the study region's [data output folder](./#Data-output-folder) (Figure 7).

![image](https://github.com/healthysustainablecities/global-indicators/assets/12984626/1ccca037-49c7-49fa-aa0b-a9ca9ecfa003)
*Figure 6. The list of generated resources is summarised in the terminal window, while a summary of core indicators for the region can be viewed on the interactive map.*

![image](images/folder_process_data_output.jpg)
*Figure 7. The list of generated folders and files following analysis and generating resources for a city.*

A log file will be generated in the study region folder that can assist with debugging [if things go wrong](./#What-if-I-get-stuck), or otherwise verifying the process has been successful and let you see some of the details of how things are processed.  For the example city, this file is `__Las Palmas de Gran Canaria__example_ES_Las_Palmas_2023_processing_log.txt`.

The file `_parameters.yml` contains a record of your project, region and data configurations that gave rise to the generated outputs.  Spatial features used in analysis as well as grid and overall city summaries are saved within a geopackage file, and CSV files of final summary results are provided too.  

The PDF reports (Figures 8 and 9) are located within the folder `_web reports`, while the maps and images generated for use in that report (Figure 10) are located in the `figures` folder.

![image](images/folder_process_data_output_reports.jpg)
*Figure 8. PDF reports in English and Spanish for Las Palmas.*

![image](images/pdf_report.jpg)
*Figure 9. Example page from the Spanish PDF policy and spatial indicators report for Las Palmas (policy results have not been completed and are are included for illustration purposes only).*

![image](images/folder_process_data_output_figures.jpg)
*Figure 10. Generated plot and map figures from the analysis of Las Palmas, with annotations in English and Spanish.*

## Compare 
You can use the `Compare` function to
- evaluate the overall impact of parameters and data used (sensitivity analyses)
- compare results of different cities (benchmarking)
- compare results for the same study region across time (monitoring)
- evaluate the impact of hypothetical scenarios or interventions through analysis of modified data to represent these

The following section provides an example of how the `compare` functionality of the GHSCI tool can be used to evaluate aspects such as those listed above.