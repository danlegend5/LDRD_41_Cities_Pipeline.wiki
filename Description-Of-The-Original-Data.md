- The original data come from the publication "[Understanding traffic capacity of urban networks](https://www.nature.com/articles/s41598-019-51539-5)" by Loder et al. (2019), except for the extra one year of data on Zurich covering 2017 to 2018.

- The document `spatial_data_preparation_description.docx` (from June 2017) describes how: (i) the raw traffic measurements were converted to time-interval aggregated data, (ii) the loop detector locations and corresponding lane coverage/links were prepared, and (iii) the underlying network data were prepared.

- The data on the loop detector locations is stored in the file `detectors.csv`. This file has data on 23,767 detectors with one line per detector. There are **23,766 unique** "city + detector ID" entries. The columns in this file are:

    `detid` = Detector ID [some entries have spaces].

    `length` = Length (km) of the road where the loop detector is located [range 0.007 to 16.684].

    `pos` = Loop detector location as a distance (km) from the downstream intersection [some values are 'NA'; range 0.0 to 6.674].

    `fclass` = Classification of the road where the loop detector is located.

    `road` = Name of the road where the loop detector is located [many have unintelligible characters].

    `limit` = Speed limit (km/h) of the road where the loop detector is located, as taken from Open Street Maps [not very reliable; some entries are 'NA', 0.0, or strings].

    `citycode` = City name [41 unique values; some are in uppercase letters, while others are in lowercase letters].

    `lanes` = Number of lanes covered by the loop detector.

    `linkid` = An ID number for the road where the loop detector is located [range 0 to 5268].

    `coords.x1` = Longitude (deg) of the loop detector [WGS84 - World geodetic system 1984].

    `coords.x2` = Latitude (deg) of the loop detector [WGS84 - World geodetic system 1984].