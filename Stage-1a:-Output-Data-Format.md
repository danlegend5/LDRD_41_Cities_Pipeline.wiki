The data on the **loop detector locations** and their corresponding link roads are stored in FITS binary table files with names of the form:

`<config.output_dir>/s1a.Loop.Detector.Locations/detectors.<DATA_SOURCE>.<COUNTRY>.<CITY>.fits`

where `DATA_SOURCE` is one of 'LD.Flow.LD.Occupancy', 'LD.Flow.LD.Speed', 'LD.Flow.LD.Occupancy.LD.Speed', or 'LD.Flow.BT.Speed'. There are **40 files**, with a total of **16,182 rows, each corresponding to a unique loop detector**. In each file, the rows are sorted by `LATITUDE`. Loop detectors were rejected at stage 1a for the following reasons:

(i) `ROAD_CLASS` from the set: {'cycleway', 'footway', 'other', 'path', 'pedestrian'} (**216 loop detectors rejected**)

(ii) `NLANES` <= 0 (**4 loop detectors rejected**)

(iii) `NLANES` >= 2 (**3,715 loop detectors rejected**)

(iv) Ambiguous rows with duplicated "`CITY` + `DETECTOR_ID`" values (**2 loop detectors rejected**)

(v) The corresponding loop detector measurements data file (raw) does not exist (**328 loop detectors rejected**)

(vi) All of the loop detector measurements have a bad `DATE` or `INTERVAL_START` value (**No loop detectors rejected**)

(vii) All of the loop detector measurements are flagged with `ERROR_FLAG` = 1 (**3,320 loop detectors rejected**)

The columns in each file are as follows:

`DETECTOR_ID`:

    - STRING

    - Loop detector ID

    - Made up exclusively from characters in the set: {'_', '-', '+', '0', ..., '9', 'a', ..., 'z', 'A', ..., 'Z'}

    - All values are unique

`LONGITUDE`:

    - FLOAT64

    - Longitude (deg; WGS84) of the loop detector

    - All values are in the range -180.0 to 180.0 inclusive with no bad values

`LATITUDE`:

    - FLOAT64

    - Latitude (deg; WGS84) of the loop detector

    - All values are in the range -90.0 to 90.0 inclusive with no bad values

    - The values are sorted into ascending order

`LENGTH`:

    - FLOAT64

    - Length (km) of the (link) road where the loop detector is located

    - All values are positive with no bad values

`POSITION`:

    - FLOAT64

    - Loop detector location as a ratio of the distance from the downstream intersection to the length of the (link) road where the loop detector is located

    - Good values are in the range 0.0 to 1.0 inclusive, while bad values are -1.0

`ROAD_CLASS`:

    - STRING

    - Classification of the (link) road where the loop detector is located (from Open Street Maps)

    - All values are from the set {'living_street', 'motorway', 'motorway_link', 'primary', 'primary_link', 'residential', 'secondary', 'secondary_link', 'service', 'tertiary', 'tertiary_link', 'trunk', 'trunk_link', 'unclassified'} with no bad values

`SPEED_LIMIT`:

    - FLOAT64

    - Speed limit (km/h) of the (link) road where the loop detector is located (from Open Street Maps)

    - Good values are positive, while bad values are -1.0

`NLANES`:

    - INT32

    - Number of lanes covered by the loop detector

    - All values are positive with no bad values

`LINK_ID`:

    - INT32

    - An ID number for the corresponding link road

    - Good values are non-negative, while bad values are -1

`LINK_PTS_LONGITUDE`:

    - FLOAT64 100-element vector

    - Longitudes (deg; WGS84) of the points mapping out the corresponding link road

    - All values are in the range -180.0 to 180.0 inclusive with no bad values

`LINK_PTS_LATITUDE`:

    - FLOAT64 100-element vector

    - Latitudes (deg; WGS84) of the points mapping out the corresponding link road

    - All values are in the range -90.0 to 90.0 inclusive with no bad values

`LINK_PTS_FLAG`:

    - INT32 100-element vector

    - Vector of flags indicating which points map out the corresponding link road [0 = Ignore; 1 = Point on the link road]

    - The order of the points is from the beginning to the end of the vector

------------------------------

The data on the **loop detector measurements (raw)** are stored in FITS binary table files with names of the form:

`<config.output_dir>/s1a.Loop.Detector.Measurements.Raw/<DATA_SOURCE>/<COUNTRY>/<CITY>/<DETECTOR_ID>/measurements.raw.<DATA_SOURCE>.<COUNTRY>.<CITY>.<DETECTOR_ID>.fits`

where `DATA_SOURCE` is one of 'LD.Flow.LD.Occupancy', 'LD.Flow.LD.Speed', 'LD.Flow.LD.Occupancy.LD.Speed', or 'LD.Flow.BT.Speed'. There are **16,182 files**, with a total of **206,045,369 rows** (all unique). For a specific "`CITY` + `DETECTOR_ID`" (i.e. for a specific file), any rows with duplicated "`DATE` + `INTERVAL_START`" entries are flagged with "`ERROR_FLAG` = 1". In each file, the rows are sorted by `DATE` and then `INTERVAL_START`. The columns in each file are as follows:

`DATE`:

    - STRING

    - Date (YYYY-MM-DD) on which the measurement was taken (local time)

    - All values are valid dates with no bad values

    - The values are sorted into ascending order

`INTERVAL_START`:

    - INT32

    - Time at the start of the aggregation time-interval (seconds after midnight local time)

    - All values are in the range 0 to 86400 inclusive with no bad values

    - For any specific DATE value, the INTERVAL_START values are sorted into ascending order

`FLOW`:

    - FLOAT64

    - Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow)

    - Good values are non-negative, while bad values are -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

`OCCUPANCY`:

    - FLOAT64

    - Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy)

    - Good values are in the range 0.0 to 1.0 inclusive, while bad values are -1.0 (flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Occupancy.LD.Speed'

    - N.B: Positive flow or speed measurements at zero occupancy are not flagged as errors

`ERROR_FLAG`:

    - INT32

    - Flag indicating an error

    - All values are 0 (no error) or 1 (error)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed'

`SPEED`:

    - FLOAT64

    - Mean vehicle speed (km/h) in the aggregation time-interval

    - Good values are non-negative, while bad values are -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Speed' or 'LD.Flow.LD.Occupancy.LD.Speed' or 'LD.Flow.BT.Speed'

------------------------------

The data on the **loop detector measurements (ARIMA)** are stored in FITS binary table files with names of the form:

`<config.output_dir>/s1a.Loop.Detector.Measurements.ARIMA/<DATA_SOURCE>/<COUNTRY>/<CITY>/<DETECTOR_ID>/measurements.ARIMA.<DATA_SOURCE>.<COUNTRY>.<CITY>.<DETECTOR_ID>.fits`

where `DATA_SOURCE` is one of 'LD.Flow.LD.Occupancy', 'LD.Flow.LD.Speed', or 'LD.Flow.BT.Speed'. There are **15,143 files**, with a total of **89,200,184 rows** (all unique). For a specific "`CITY` + `DETECTOR_ID`" (i.e. for a specific file), any rows with duplicated "`DATE` + `INTERVAL_START`" entries are flagged with "`ERROR_FLAG` = 1". In each file, the rows are sorted by `DATE` and then `INTERVAL_START`. The columns in each file are as follows:

`DATE`:

    - STRING

    - Date (YYYY-MM-DD) on which the measurement was taken (local time)

    - All values are valid dates with no bad values

    - The values are sorted into ascending order

`INTERVAL_START`:

    - INT32

    - Time at the start of the aggregation time-interval (seconds after midnight local time)

    - All values are in the range 0 to 86400 inclusive with no bad values

    - For any specific DATE value, the INTERVAL_START values are sorted into ascending order

`FLOW`:

    - FLOAT64

    - Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow)

    - Good values are non-negative, while bad values are -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

`OCCUPANCY`:

    - FLOAT64

    - Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy)

    - Good values are in the range 0.0 to 1.0 inclusive, while bad values are -1.0 (flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Occupancy'

    - N.B: Positive flow or speed measurements at zero occupancy are not flagged as errors

`ERROR_FLAG`:

    - INT32

    - Flag indicating an error

    - All values are 0 (no error) or 1 (error)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Speed'

`SPEED`:

    - FLOAT64

    - Mean vehicle speed (km/h) in the aggregation time-interval

    - Good values are non-negative, while bad values are -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Speed' or 'LD.Flow.BT.Speed'

`ARIMA_FLOW`:

    - FLOAT64

    - ARIMA-smoothed flow (veh/hour)

    - Good values are non-negative, while bad values are -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Occupancy' or 'LD.Flow.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

`ARIMA_OCCUPANCY`:

    - FLOAT64

    - ARIMA-smoothed occupancy

    - Good values are in the range 0.0 to 1.0 inclusive, while bad values are -1.0 (flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Occupancy'

`ARIMA_SPEED`:

    - FLOAT64

    - ARIMA-smoothed mean vehicle speed (km/h) in the aggregation time-interval

    - Good values are non-negative, while bad values are -1.0 (if DATA_SOURCE = 'LD.Flow.LD.Speed', then the bad values are also flagged with ERROR_FLAG = 1)

    - This column is only present if DATA_SOURCE = 'LD.Flow.LD.Speed' or 'LD.Flow.BT.Speed'

------------------------------

Stage 1a creates two **summary statistics files**:

`<config.output_dir>/s1a.Loop.Detector.Locations/summary.statistics.of.detectors.per.city.txt`

`<config.output_dir>/s1a.Loop.Detector.Locations/summary.statistics.of.measurements.per.city.detector.txt`