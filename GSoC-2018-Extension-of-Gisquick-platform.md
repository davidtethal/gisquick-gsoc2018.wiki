* [Introduction](#introduction)
* [Project information](#project-information)
    * [Overview](#overview)
    * [Main goals](#main-goals)
    * [Proposal](#proposal)
* [Development](#development)
    * [Repositories](#repositories)
* [#Overview Timeline](#overview-timeline)
* [#Progress Timeline](#progress-timeline)

# Introduction

* Name : David Těthal
* Country : Czech republic
* School : Czech technical university in Prague
* Email : davidtethal@gmail.com

# Project information

### Overview

My project will extend a basic filtering tool that is being developed as a part of my final thesis. Currently it is focused on spatio-temporal vector data filtering only. I would like to add support for general spatio-temporal both vector and raster data, as well as other functionalities that will make it easy to handle by every client and make the data publishing more effective.

### Main goals

The purpose of my GSoC project is to add more functionalities into current filtering of vector data, namely simple query builder and advanced filtering and animating methods. Another and the most important step will be the implementation of raster data filtering. In order to support raster data, there will be changes made in Gisquick plugin for QGIS and probably also in QGIS server itself.

### Proposal

[Proposal document](https://docs.google.com/document/d/1Lids_mp0mHabRkFO1XQ5ZLY4nqUtpxdSF5gzHvkzY3E/edit?usp=sharing)

# Development

### Repositories

Gisquick client branch
https://github.com/davidtethal/gisquick-gsoc2018

Gisquick QGIS plugin
https://github.com/davidtethal/gisquick-qgis-plugin-gsoc2018

# Overview Timeline

### Phase 1 (May 14, 2018 - June 15)
Review possible raster data filtering ideas. Improve animation for spatio-temporal filter. Animations should respect data discontinuity. changing client filtering tools responsivity in order to satisfy need of all devices (desktop, tablet, mobile phones).

### Phase 2 (June 15, 2018 - July 9)
QGIS server changes in order to support Qdate time format. Add support for spatio-temporal raster data. Changing of Gisquick UI for raster data support. QGIS server changes in order to support Qdate time format. review of QGIS server changes and Qdate implementation. Add raster data support into Gisquick plugin

### Phase 3 (July 13, 2018 - August 6)
Add support for filtering multiple raster layers at the same time. Add raster data filter settings for multiple layers similar as vector data. Optionally adding raster support into the current filtering tool. Add possibility for user to create a new layer made of filtered data. Add functionality for simple raster data animations. Submitting code and evaluations

# Progress Timeline

## Community Bonding Period (April 23 - May 14)
#### TO DO
- research QGIS 3 support (currently Gisquick supports QGIS2 only)
- research Qdate format implementation into QGIS server
- current features review
- merge final thesis development into GSoC repositories
#### DONE
- make wiki page
- create development repositories

## Week 1 (14th May - 20th May)
#### TO DO
- review possible raster data filtering ideas
- make samples
#### DONE

## Week 2 (21st May - 27th May)
#### TO DO
- add simplified query builder for easier data filtering on client side that will extend recent filtering using slider
#### DONE

## Week 3 (28th May - 3rd June) 
#### TO DO
- improve animation for spatio-temporal filter
- animations should respect data discontinuity
#### DONE

## Week 4 (4th June - 10th June)
- extra time in case of delay in extra filtering features implementation part 
#### TO DO
- changing client filtering tools responsivity in order to satisfy need of all devices (desktop, tablet, mobile phones)
#### DONE

## Week 5 (11th June - 17th June)
- first evaluation of vector data filter widgets
#### TO DO
- QGIS server changes in order to support Qdate time format
#### DONE

## Week 6 (18th June - 24th June) 
#### TO DO
- add support for spatio-temporal raster data
- changing of Gisquick UI for raster data support
- QGIS server changes in order to support Qdate time format
#### DONE

## Week 7 (25th June - 1st July)
- extra time in case of additional QGIS server changes
#### TO DO
#### DONE

## Week 8 (2nd July - 8th July) 
- second evaluation
#### TO DO
- review of QGIS server changes and Qdate implementation
- add raster data support into Gisquick plugin
#### DONE

## Week 9 (9th July - 15th July)
#### TO DO
- add support for filtering multiple raster layers at the same time
- add raster data filter settings for multiple layers similar as vector data
- optionally adding raster support into the current filtering tool 
#### DONE

## Week 10(16th July - 22nd July)
#### TO DO
- add possibility for user to create a new layer made of filtered data
#### DONE

## Week 11(23th July –29th July)
#### TO DO
- add functionality for simple raster data animations
#### DONE

## Week 12(30th July – 6th Aug)
- spare week for testing and bug fix
#### TO DO
- submitting code and evaluations
#### DONE

