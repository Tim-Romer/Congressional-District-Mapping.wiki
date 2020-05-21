# Introduction

Our project revolves around congressional districts and creating them in a fair and even way such that the American population is represented equally. Gerrymandering, the act of drawing congressional districts such that they present an advantage to a given political party, is an unfortunate byproduct of today’s political system. As such, we have been tasked with finding a way to draw these districts through an unbiased use of math and algorithms to ensure that each district fairly and equally represents the general population. 

Purpose: To create unbiased congressional districts in Ohio through the use of algorithms

Audience: Miami University students and faculty

# Project Decomposition

## Front-End
* HTML
* CSS
* Bootstrap 4.3.1
* Javascript
  * Leaflet.js 1.5.1
* JQuery 3.4.1

## Back-End
* PHP

## Algorithms
* Python

## Data Analysis
* Jupyter Notebooks
* Python

# Software Stack & Versions

## Languages
* Python 3.6
* Jupyter 4.1

## Libraries
* Necessary
  * CSV 
    * This library is used to read and write to CSV (comma seperated value) files.
    * csv.reader used to read a CSV file.
  * JSON
    * Similar to CSV, but for JSON file format. 
    * json.dump used to write to a JSON file.
  * NUMPY
    * Scientific Python math library.
    * numpy.array used to create fast arrays of the data used in this project.
  * RANDOM
    * Library used for random sampling of a list/set.
    * random.sample used to find initial random centers. 
  * MATH
    * Standard Python math library
    *Math.sqrt function used for finding geo-center between two data points.
  * PANDAS
    * Pandas is a data analysis library
    * pd.read_csv reads a csv file and returns a data frame object, specific to the panda library. 
  * OS
    * Standard python library to interact with your operating system
  * Census
    * Library that will connect to the US Census API
  * US
    * Library for all US fips codes
  * dbfread
    * Library for loading data from .dbf file
* Extra

  * PPRINT

# Data Flow

## Obtaining Data

All of the datafiles you need are in the repository but if you want to resource the data, here are the instructions to get it:
1. Go to census.gov/cgi-bin/geo/shapefiles/index.php
2. Select 2017 for Select Year
3. Select Census Tracts for Select a layer type
4. Click Submit
5. Select Ohio for Select a State
6. Inside the zip file you just downloaded, it will be `tlp_2017_39_tract.shp`

You will need to run the romer initial data discovery notebook to obtain the initial .csv files for the algorithms.

## Data Flow through the algorithms

1. Run `Splitline.py` in the splitline directory.
2. Run `lloyd_fixed_split.py` in the lloyd directory.
3. In the parent directory, AlgorithmDevelopment, run `result_to_geo.py`. It will produce the `result_Splitline.json` and `result_Lloyd.json` json files.
4. Move these two json files into the front-end directory in the components folder.
5. Push the changes to the front-end directory to git and it will auto deploy to the heroku app.

![](https://github.com/StevKast/Congressional-District-Mapping/blob/master/wiki/Data%20Flow.jpg)

# Lloyd Algorithm Details
Folder: Lloyd.

There have been several iterations of this algorithm in attempts to make compact, 
contiguous congressional districts.

Authors: Tim Romer, Gauthier Knox Kelly

Iterations:
1. `lloyd.py`: A test script that worked to read in all tracts and add them to congressional districts.
2. `lloyd2.py`: Script that iteratively recentered districts to add the nearest tract to eventually reach a convergence.
3. `lloyd_tim.py`: Iteration that added a population constraint that attempted to limit the population allowed in each district. 
This lead to a large amount of contiguity issues among districts.
4. `lloyd_tim2.py`: Iteration that focused on balancing the amount of tracts to each district. Another attempt to balance the 
populations. This had mixed results because the population dispartiy among tracts, that were supposed to have even 
populations, was greater than expected.
5. `lloyd_tim3.py`: Iteration that only added tracts to districts, in an iterative manner, that had the lowest population. This 
proved to succeed in the goal of creating evenly populated districts but this still produced contiguity issues.
6. `lloyd_fixed.py`: This will likely feature fixed starting points across the state and prevent the optimization of centers 
in order to allow the districts to grow organically and not overlap like in the past.
7. `lloyd_fixed_split.py`: This iteration built on the previous with fixing the district centers but in order to help the contiguity issue, once the tracts added has reached a certain percentage, the tracts will only add to the closest district.

Issues:
- The main issue is that the districts that are being generated are not continous.
...There seems to be a correlation between the balance of populations and degree of a district being contiguous. The more balanced the populations are, the less contiguous a district is.

For full algorithm explanation with complete documentation, please see `lloyd_fixed_split.py`. This python script is fully commented and you should be able to follow the algorithm closely.

# Splitline Algorithm Details

Folder: Splitline.

There have been three main iterations for this algorithm.

1. `iteration1.py`: The first iteration of this algorithm looped through all census tracts and split the data into two subsets, both with equal population. This was done recursively with each subset until 16 equally-populated districts were created. This iteration saw non-continuous districts because the tracts were not sorted in any meaninful way at the start.

2. `iteration2.py`: The second iteration of this algorithm first sorted the census tracts by each of the tract's distance to the north-eastmost tract. In this way, as the tracts were sorted into 16 districts, the districts would be continuous. This iteration resulted in zebra like pattern where each district was a ring around the north-east most tract by which each tract was sorted.

3. `Splitline.py`: The third iteration had to address the ring-like splits in the second iteration. All tracts were ordered based on the single tract no matter where the district was. Because of this, we had to change how each district being split ordered its tracts before splitting. To do this, each large district would be ordered based on the four corners of the district itself. It was then split based on all four of those orders, and the shortest split was calculated. This made it possible to truly divide each district based on the shortest line possible, and made the districts look more natural. The result of this iteration was a great improvement. Some districts still had one or two tracts not attached, but overall the districts looked contiguous and compact.

Current:
- Splitline.py is most current algorithm source code file. 
- Code is commented to explain each major decision point and data flow.
- Current algorithm chooses shortest split from 4 tract orders. With tract data, order of tract is important in splitting up into districts, so how you order the tracts determines where the split will take place.

Issues:
- The main issues with this algorithm is some of the disconnected districts. Examples of this method online use density maps and so lines are always straight and approximate, whereas using granular tract data makes the districts more precise but more jagged.

Author: Brian Fotheringham

# Front-End

The front end of the application is located in a different repository for clarity and decoupling.
The documentation for the front end can be found here: [Front End Documentation](https://github.com/StevKast/Congressional-District-Mapping-SPA/wiki)

