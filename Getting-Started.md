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