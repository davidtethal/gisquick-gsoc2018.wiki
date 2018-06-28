## Problem

[FILTER](https://docs.qgis.org/testing/en/docs/user_manual/working_with_ogc/server/services.html) parameter supported by QGIS WMS service allows select a subset of layers. This may be used for selecting layer features depending on time. Current filter parameter time information stored in both string or integer formats. In case that the time information is stored as a QDate, parameter filter doesn't work. 

The problem is with string and date format comparison. In Query Builder on QGIS desktop this problem may be avoid by using cast(). This function converts expression from one data type to another. However this approach cant be used in URL.

Solution of this problem should find a way how to use attributes containing QDate in Filter parameter or alternative way without need of Filter parameter. 

## Solutions
- Add WMS Time support in QGIS server [here](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/110)