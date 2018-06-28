## Problem

[FILTER](https://docs.qgis.org/testing/en/docs/user_manual/working_with_ogc/server/services.html) parameter supported by QGIS WMS service allows select a subset of layers. This may be used for selecting layer features depending on time. Currently time information may be stored as string or integer. In case that time information is stored as a QDate parameter filter doesn't work.    
