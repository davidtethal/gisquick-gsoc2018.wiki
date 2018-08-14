# Abstract

[Gisquick](http://gisquick.org) is designed as an open source platform for publishing geospatial data in the sense of rapid sharing QGIS projects on the web. The platform consists of QGIS plugin, Django-based server application, QGIS server, and web/mobile clients. The clients are designed with a goal to put together minimal set of functions for useful generic responsive web and mobile friendly mapping application.

The main goal of this project is extend a basic filtering tool that was being developed as a part of my final thesis. Originaly it is focused on spatio-temporal vector data filtering only with simple animation that was implemented as a proof of concept. This project focuses on support for general spatio-temporal both vector and raster data and adds other functionalities into Gisquick web client that makes map features selection more powerful with various of options. 

Another important part of this project was focused on Gisquick plugin for QGIS. Before any QGIS project may be used in Gisquick map platform, It has to be published using QGIS plugin. This project add more options for publishing raster and vector layers. Publication with new functionality in Gisquick plugin gives user real time time data validation with various option and in the same time keeps process simple and easy to handle.  

# State of Gisquick spatio-temporal support before GSoC 2018

There was already simple tool implemented in Gisquick before the work on GSoC 2018 begun. It was made during my final thesis mostly as a proof of concept focused only on vector filtration without many functions or design that corresponded to other platform components. Web client offered double range slider and time pickers and animation button. It allowed used to filter data by exact range and make simple animation without any settings.

Setting of time layers in Gisquick plugin for QGIS had just two basic functions. There were two como-boxes for each vector layer. First one defined layer attribute that contained time values. Second was used for setting of time format that displayed data in web client. Once time layers were set, other needed parameters were computed but in case of error user would not notice that any error occurred and what was a reason. 
