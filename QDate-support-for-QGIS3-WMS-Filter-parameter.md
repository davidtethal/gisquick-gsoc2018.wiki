## Problem

[FILTER](https://docs.qgis.org/testing/en/docs/user_manual/working_with_ogc/server/services.html) parameter supported by QGIS WMS service allows select a subset of layers. This may be used for selecting layer features depending on time. Time information may be stored as string or integer. Currently filter parameter supports both formats. In case that the time information is stored as a QDate, parameter filter doesn't work. 

Apparently there is a problem with comparison of string and date. In Query Builder on QGIS desktop this problem may be avoid by using cast("date" as character). This function converts expression from one data type to another. However this approach cant be used in URL.       
