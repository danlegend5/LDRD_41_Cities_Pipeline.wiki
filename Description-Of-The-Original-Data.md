The original data come from the publication "[Understanding traffic capacity of urban networks](https://www.nature.com/articles/s41598-019-51539-5)" by Loder et al. (2019), except for the extra one year of data on Zurich covering 2017 to 2018.

------------------------------

The document `spatial_data_preparation_description.docx` (from June 2017) describes how: (i) the raw traffic measurements were converted to time-interval aggregated data, (ii) the loop detector locations and corresponding lane coverage/links were prepared, and (iii) the underlying network data were prepared.

------------------------------

The data on the loop detector locations are stored in the file `detectors.csv`. This file has data on 23,767 detectors with one row per detector. There are **23,766 unique** "`citycode` + `detid`" entries. The columns in this file are:

`detid` = Detector ID [some entries have spaces].

`length` = Length (km) of the road where the loop detector is located [range 0.007 to 16.684].

    `pos` = Loop detector location as a distance (km) from the downstream intersection [some values are 'NA'; range 0.0 to 6.674].

    `fclass` = Classification of the road where the loop detector is located, as taken from Open Street Maps.

    `road` = Name of the road where the loop detector is located [many have unintelligible characters].

    `limit` = Speed limit (km/h) of the road where the loop detector is located, as taken from Open Street Maps [not very reliable; some entries are 'NA', 0.0, or strings].

    `citycode` = City name [41 unique values; some are in uppercase letters, while others are in lowercase letters].

    `lanes` = Number of lanes covered by the loop detector.

    `linkid` = An ID number for the road where the loop detector is located [range 0 to 5268].

    `coords.x1` = Longitude (deg) of the loop detector [WGS84 - World geodetic system 1984].

    `coords.x2` = Latitude (deg) of the loop detector [WGS84 - World geodetic system 1984].

- The data on the roads where the loop detectors are located are stored in the file `links.csv`. These roads are referred to as link roads. This file has 143,389 rows with N rows corresponding to a single link road (N can vary). There are **143,389 unique** "`city` + `id` + `order`" entries. The columns in this file are:

    `long` = Longitude (deg) of a point on a link road [WGS84 - World geodetic system 1984].

    `lat` = Latitude (deg) of a point on a link road [WGS84 - World geodetic system 1984].

    `order` = Index of the point in the set of points making up a link road [range 1 to 87].

    `piece` = Ignore.

    `id` = An ID number for the link road the point belongs to [range 0 to 5223].

    `group` = Ignore.

    `city` = City name [41 unique values; all are in lowercase letters].

------------------------------

- Most of the data on the loop detector measurements are stored in the file `loops_measurements.csv`. This file has 175,379,738 rows with one row per measurement. There are **173,004,278 unique rows**. The data on 'innsbruck' and 'zurich' should be ignored. The columns in this file are:

    `day` = Date (YYYY-MM-DD) on which the measurement was taken (local time) [range 2008-05-16 to 2018-02-26].

    `interval` = Time at the start of the aggregation time-interval (seconds after midnight local time).

    `detid` = Detector ID [some entries have spaces].

    `flow` = Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow).

    `occ` = Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy).

    `error` = Flag indicating an error [values 0 and 'NA' are not errors; values 1 and 2 are errors].

    `city` = City name [41 unique values; all are in lowercase letters].

    `speed` = Average vehicle speed (km/h) in the aggregation time-interval.
    
------------------------------

- The file `loops_measurements_arima.csv` stores the ARIMA-smoothed version of the loop detector flow, occupancy, and speed measurements from `loops_measurements.csv`. This file has 123,322,998 rows with one row per measurement. There are **123,319,071 unique rows**. The data on 'innsbruck' and 'zurich' should be ignored. The columns in this file are the same as in `loops_measurements.csv`, except for the following extra columns:

    `arima.flow` = ARIMA-smoothed flow (veh/hour).

    `arima.occ` = ARIMA-smoothed occupancy.

    `arima.speed` = ARIMA-smoothed average vehicle speed (km/h) in the aggregation time-interval.

------------------------------

- The file `loops_measurements_innsbruck_corrected.csv` stores the corrected data for 'innsbruck'. This file has 133,632 rows with one row per measurement. There are **133,632 unique rows**. The columns in this file are:

    `day` = Date (DD-MM-YYYY) on which the measurement was taken (local time).

    `detid` = Detector ID.

    `outlier` = Ignore.

    `flow` = Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow).

    `occ` = Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy).

    `speed` = Average vehicle speed (km/h) in the aggregation time-interval.

    `error` = Flag indicating an error [values 0 and 'NA' are not errors; values 1 and 2 are errors].

    `arima.flow` = ARIMA-smoothed flow (veh/hour).

    `arima.speed` = ARIMA-smoothed average vehicle speed (km/h) in the aggregation time-interval.

    `interval` = Time at the start of the aggregation time-interval (seconds after midnight local time).

------------------------------

- The file `loops_measurements_zurich_corrected.csv` stores the corrected data for 'zurich'. This file has 2,551,754 rows with one row per measurement. There are **2,551,754 unique rows**. The columns in this file are:

    `day` = Date (DD-MM-YYYY) on which the measurement was taken (local time).

    `detid` = Detector ID.

    `outlier` = Ignore.

    `flow` = Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow).

    `occ` = Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy).

    `error` = Flag indicating an error [values 0 and 'NA' are not errors; values 1 and 2 are errors].

    `plaus` = Ignore.

    `arima.flow` = ARIMA-smoothed flow (veh/hour).

    `arima.occ` = ARIMA-smoothed occupancy.

    `interval` = Time at the start of the aggregation time-interval (seconds after midnight local time).

------------------------------

- The file `loops_measurements_zurich_3min_1year.csv` stores the extra year of data for 'zurich' (2017-2018). This file has 116,858,400 rows with one row per measurement. There are **116,858,400 unique rows**. The columns in this file are:

    `detid` = Detector ID.

    `day` = Date (DD-MM-YYYY) on which the measurement was taken (local time).

    `interval` = Time at the start of the aggregation time-interval (seconds after midnight local time).

    `flow` = Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow).

    `occ` = Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy).

    `arima.flow` = ARIMA-smoothed flow (veh/hour).

    `arima.occ` = ARIMA-smoothed occupancy.

    `error` = Flag indicating an error [values 0 and 'NA' are not errors; values 1 and 2 are errors].

------------------------------

- The files with prefix `network_` and extensions `.dbf`, `.prj`, `.shp`, `.shx` are network files from Open Street Maps, which have various problems in the network representation. The files with prefix `graph_` and extensions `.dbf`, `.prj`, `.shp`, `.shx` are improved versions (manually modified) of the `network_` files. These files store the data on the underlying networks in each city. Use `QGIS` or `ArcGIS` to read in these files (open the `.shp` file).