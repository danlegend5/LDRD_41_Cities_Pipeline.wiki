The data on the **loop detector locations** and their corresponding link roads are stored in FITS binary table files with names of the form:

`<config.output_dir>/s1b.Loop.Detector.Locations/detectors.<DATA_SOURCE>.<COUNTRY>.<CITY>.fits`

where `DATA_SOURCE` is one of 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Occupancy.LD.Speed'. There are **27 files**, with a total of **???should be 14,346??? rows, each corresponding to a unique loop detector**. In each file, the rows are sorted by `LATITUDE`. Loop detectors were rejected at stage 1b for the following reasons:

(i) All of the loop detectors from the following cities were rejected (see the script `s1b_filter_data.py` for the reasons): birmingham (**66 loop detectors rejected**), bolton (**166 loop detectors rejected**), duisburg (**190 loop detectors rejected**), frankfurt (**112 loop detectors rejected**), groningen (**55 detectors rejected**), innsbruck (**16 loop detectors rejected**), manchester (**181 loop detectors rejected**), melbourne (**1,630 detectors rejected**), munich (**520 loop detectors rejected**), paris (**247 loop detectors rejected**), rotterdam (**259 loop detectors rejected**), torino (**399 loop detectors rejected**), utrecht (**1,072 detectors rejected**), vilnius (**581 loop detectors rejected**)

(ii) `ROAD_CLASS` from the set: {'cycleway', 'footway', 'other', 'path', 'pedestrian'} (**133 loop detectors rejected**)

(iii) `NLANES` <= 0 (**4 loop detectors rejected**)

(iv) Ambiguous rows with duplicated "`CITY` + `DETECTOR_ID`" values (**2 loop detectors rejected**)

(v) The corresponding loop detector measurements data file (raw) does not exist (**129 loop detectors rejected**)

(vi) All of the loop detector measurements have a bad `DATE` or `INTERVAL_START` value (**No loop detectors rejected**)

(vii) All of the loop detector measurements are flagged with `ERROR_FLAG` = 1 (**2,990 loop detectors rejected**)

(viii) The number of good loop detector measurements (raw) is less than the minimum required (**669 loop detectors rejected**)

`DETECTOR_ID`:

    - STRING

    - Detector ID

    - Only characters from the set: {'_', '-', '+', '0', ..., '9', 'a', ..., 'z', 'A', ..., 'Z'}

`LONGITUDE`:

    - FLOAT64

    - Longitude (deg) of the loop detector

    - Acceptable range: -180.0 to 180.0

    - No bad values

`LATITUDE`:

    - FLOAT64

    - Latitude (deg) of the loop detector

    - Acceptable range: -90.0 to 90.0

    - No bad values

`LENGTH`:

    - FLOAT64

    - Length (km) of the corresponding link road

    - Acceptable range: positive

    - No bad values

`POSITION`:

    - FLOAT64

    - Loop detector location as a ratio of the distance from the downstream intersection to the length of the link road

    - Acceptable range: 0.0 to 1.0

    - Bad values = -1.0

`ROAD_CLASS`:

    - STRING

    - Classification of the corresponding link road (from Open Street Maps)

    - Acceptable values from the set: {'living_street', 'motorway', 'motorway_link', 'primary', 'primary_link', 'residential', 'secondary', 'secondary_link', 'service', 'tertiary', 'tertiary_link', 'trunk', 'trunk_link', 'unclassified'}

    - No bad values

`SPEED_LIMIT`:

    - FLOAT64

    - Speed limit (km/h) of the corresponding link road (from Open Street Maps)

    - Acceptable range: positive

    - Bad values = -1.0

`NLANES`:

    - INT32

    - Number of lanes covered by the loop detector

    - Acceptable range: positive

    - No bad values

`LINK_ID`:

    - INT32

    - An ID number for the corresponding link road

    - Acceptable range: non-negative

    - Bad values = -1

`LINK_PTS_LONGITUDE`:

    - FLOAT64 100-vector

    - Longitudes (deg) of the points mapping out the corresponding link road

    - Acceptable range: -180.0 to 180.0

`LINK_PTS_LATITUDE`:

    - FLOAT64 100-vector

    - Latitudes (deg) of the points mapping out the corresponding link road

    - Acceptable range: -90.0 to 90.0

`LINK_PTS_FLAG`:

    - INT32 100-vector

    - Vector of flags indicating which points map out the corresponding link road [0 = Ignore; 1 = Point on the link road]

    - The order of the points is from the beginning to the end of the vector

------------------------------

The data on the **loop detector measurements (raw)** are stored in FITS binary table files with names of the form:

`<config.output_dir>/s1a.Loop.Detector.Measurements.Raw/<DATA_SOURCE>/<COUNTRY>/<CITY>/<DETECTOR_ID>/measurements.raw.<DATA_SOURCE>.<COUNTRY>.<CITY>.<DETECTOR_ID>.fits`

where `DATA_SOURCE` is one of 'LD.Flow.LD.Occupancy', 'LD.Flow.LD.Speed', 'LD.Flow.LD.Occupancy.LD.Speed', or 'LD.Flow.BT.Speed'. There are **19,579 files**, with a total of **225,328,752 rows** (all unique). For a specific "`CITY` + `DETECTOR_ID`" (i.e. for a specific file), any rows with duplicated "`DATE` + `INTERVAL_START`" entries are flagged with "`ERROR_FLAG` = 1". In each file, the rows are sorted by `DATE` and then `INTERVAL_START`. The columns in each file are as follows:

`DATE`:

    - STRING

    - Date (YYYY-MM-DD) on which the measurement was taken (local time)

    - No bad values

`INTERVAL_START`:

    - INT32

    - Time at the start of the aggregation time-interval (seconds after midnight local time)

    - Acceptable range: non-negative

    - No bad values

`FLOW`:

    - FLOAT64

    - Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow)

    - Acceptable range: non-negative

    - Bad values = -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

`OCCUPANCY`:

    - FLOAT64

    - Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy)

    - Acceptable range: 0.0 to 1.0

    - Bad values = -1.0 (flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Occupancy.LD.Speed'

`ERROR_FLAG`:

    - INT32

    - Flag indicating an error

    - Acceptable values: 0 (no error) or 1 (error)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed'

`SPEED`:

    - FLOAT64

    - Average vehicle speed (km/h) in the aggregation time-interval

    - Acceptable range: non-negative

    - Bad values = -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed' or 'LD.Flow.BT.Speed'

------------------------------

The data on the **loop detector measurements (ARIMA)** are stored in FITS binary table files with names of the form:

`<config.output_dir>/s1a.Loop.Detector.Measurements.ARIMA/<DATA_SOURCE>/<COUNTRY>/<CITY>/<DETECTOR_ID>/measurements.ARIMA.<DATA_SOURCE>.<COUNTRY>.<CITY>.<DETECTOR_ID>.fits`

where `DATA_SOURCE` is one of 'LD.Flow.LD.Occupancy', 'LD.Flow.LD.Speed', 'LD.Flow.LD.Occupancy.LD.Speed', or 'LD.Flow.BT.Speed'. There are **18,303 files**, with a total of **184,048,596 rows** (all unique). For a specific "`CITY` + `DETECTOR_ID`" (i.e. for a specific file), any rows with duplicated "`DATE` + `INTERVAL_START`" entries are flagged with "`ERROR_FLAG` = 1". In each file, the rows are sorted by `DATE` and then `INTERVAL_START`. The columns in each file are as follows:

`DATE`:

    - STRING

    - Date (YYYY-MM-DD) on which the measurement was taken (local time)

    - No bad values

`INTERVAL_START`:

    - INT32

    - Time at the start of the aggregation time-interval (seconds after midnight local time)

    - Acceptable range: non-negative

    - No bad values

`FLOW`:

    - FLOAT64

    - Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow)

    - Acceptable range: non-negative

    - Bad values = -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

`OCCUPANCY`:

    - FLOAT64

    - Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy)

    - Acceptable range: 0.0 to 1.0

    - Bad values = -1.0 (flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Occupancy.LD.Speed'

`ERROR_FLAG`:

    - INT32

    - Flag indicating an error

    - Acceptable values: 0 (no error) or 1 (error)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed'

`SPEED`:

    - FLOAT64

    - Average vehicle speed (km/h) in the aggregation time-interval

    - Acceptable range: non-negative

    - Bad values = -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed' or 'LD.Flow.BT.Speed'

`ARIMA_FLOW`:

    - FLOAT64

    - ARIMA-smoothed flow (veh/hour)

    - Acceptable range: non-negative

    - Bad values = -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

`ARIMA_OCCUPANCY`:

    - FLOAT64

    - ARIMA-smoothed occupancy

    - Acceptable range: 0.0 to 1.0

    - Bad values = -1.0 (flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Occupancy.LD.Speed'

`ARIMA_SPEED`:

    - FLOAT64

    - ARIMA-smoothed average vehicle speed (km/h) in the aggregation time-interval

    - Acceptable range: non-negative

    - Bad values = -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed' or 'LD.Flow.BT.Speed'

------------------------------

Stage 1b creates two **summary statistics files**:

`<config.output_dir>/s1a.Loop.Detector.Locations/summary.statistics.of.detectors.per.city.txt`

`<config.output_dir>/s1a.Loop.Detector.Locations/summary.statistics.of.measurements.per.city.detector.txt`