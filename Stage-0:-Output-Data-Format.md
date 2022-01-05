The data on the **loop detector locations** and their corresponding link roads are stored in FITS binary table files with names of the form:

`<config.output_dir>/s0.Loop.Detector.Locations/detectors.<COUNTRY>.<CITY>.fits`

There are **41 files**, with a total of 23,767 rows, of which **23,766 correspond to unique loop detectors**. In each file, the rows are sorted by `LATITUDE`. The columns in each file are as follows:

`DETECTOR_ID`:

    - STRING

    - Loop detector ID

    - Made up exclusively from characters in the set: {'_', '-', '+', '0', ..., '9', 'a', ..., 'z', 'A', ..., 'Z'}

`LONGITUDE`:

    - FLOAT64

    - Longitude (deg; WGS84) of the loop detector

    - All values are in the range -180.0 to 180.0 inclusive with no bad values

    - Actual range: -118.303 to 145.080

`LATITUDE`:

    - FLOAT64

    - Latitude (deg; WGS84) of the loop detector

    - All values are in the range -90.0 to 90.0 inclusive with no bad values

    - The values are sorted into ascending order

    - Actual range: -37.87 to 54.70

`LENGTH`:

    - FLOAT64

    - Length (km) of the (link) road where the loop detector is located

    - All values are positive with no bad values

    - Actual range: 0.00719 to 16.684

`POSITION`:

    - FLOAT64

    - Loop detector location as a distance (km) from the downstream intersection

    - Good values are non-negative, while bad values are -1.0

    - Actual range: 0.0 to 6.67

`ROAD_CLASS`:

    - STRING

    - Classification of the (link) road where the loop detector is located (from Open Street Maps)

`SPEED_LIMIT`:

    - FLOAT64

    - Speed limit (km/h) of the (link) road where the loop detector is located (from Open Street Maps)

    - Good values are positive, while bad values are -1.0

    - Actual range: 17.6 to 100.0

`NLANES`:

    - INT32

    - Number of lanes covered by the loop detector

    - Good values are positive, while bad values are -1

    - Actual range: 1 to 9

`LINK_ID`:

    - INT32

    - An ID number for the corresponding link road

    - Good values are non-negative, while bad values are -1

    - Actual range: 0 to 5268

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

`<config.output_dir>/s0.Loop.Detector.Measurements.Raw/<COUNTRY>/<CITY>/<DETECTOR_ID>/measurements.raw.<COUNTRY>.<CITY>.<DETECTOR_ID>.fits`

There are **23,590 files**, with a total of **265,663,941 rows** (all unique). For a specific "`CITY` + `DETECTOR_ID`" (i.e. for a specific file), any rows with duplicated "`DATE` + `INTERVAL_START`" entries are flagged with "`ERROR_FLAG` = 1". In each file, the rows are sorted by `DATE` and then `INTERVAL_START`. The columns in each file are as follows:

`DATE`:

    - STRING

    - Date (YYYY-MM-DD) on which the measurement was taken (local time)

    - Good values are valid dates, while bad values are 0000-00-00

    - The values are sorted into ascending order

    - Actual range: 2008-05-16 to 2018-06-30

`INTERVAL_START`:

    - INT32

    - Time at the start of the aggregation time-interval (seconds after midnight local time)

    - Good values are in the range 0 to 86400 inclusive, while bad values are -1

    - For any specific DATE value, the INTERVAL_START values are sorted into ascending order 

    - Actual range: 0 to 86400

`FLOW`:

    - FLOAT64

    - Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow)

    - Good values are non-negative, while bad values are -1.0

`OCCUPANCY`:

    - FLOAT64

    - Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy)

    - Good values are in the range 0.0 to 1.0 inclusive, while bad values are -1.0

    - Actual range: 0.0 to 1.0

    - N.B: Positive flow or speed measurements at zero occupancy are not flagged as errors

`ERROR_FLAG`:

    - INT32

    - Flag indicating an error

    - All values are 0 (no error) or 1 (error)

`SPEED`:

    - FLOAT64

    - Mean vehicle speed (km/h) in the aggregation time-interval

    - Good values are non-negative, while bad values are -1.0

------------------------------

The data on the **loop detector measurements (ARIMA)** are stored in FITS binary table files with names of the form:

`<config.output_dir>/s0.Loop.Detector.Measurements.ARIMA/<COUNTRY>/<CITY>/<DETECTOR_ID>/measurements.ARIMA.<COUNTRY>.<CITY>.<DETECTOR_ID>.fits`

There are **20,816 files**, with a total of **122,313,754 rows** (all unique). For a specific "`CITY` + `DETECTOR_ID`" (i.e. for a specific file), any rows with duplicated "`DATE` + `INTERVAL_START`" entries are flagged with "`ERROR_FLAG` = 1". In each file, the rows are sorted by `DATE` and then `INTERVAL_START`. The columns in each file are as follows:

`DATE`:

    - STRING

    - Date (YYYY-MM-DD) on which the measurement was taken (local time)

    - Good values are valid dates, while bad values are 0000-00-00

    - The values are sorted into ascending order

`INTERVAL_START`:

    - INT32

    - Time at the start of the aggregation time-interval (seconds after midnight local time)

    - Good values are in the range 0 to 86400 inclusive, while bad values are -1

    - For any specific DATE value, the INTERVAL_START values are sorted into ascending order

`FLOW`:

    - FLOAT64

    - Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow)

    - Good values are non-negative, while bad values are -1.0

`OCCUPANCY`:

    - FLOAT64

    - Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy)

    - Good values are in the range 0.0 to 1.0 inclusive, while bad values are -1.0

    - N.B: Positive flow or speed measurements at zero occupancy are not flagged as errors

`ERROR_FLAG`:

    - INT32

    - Flag indicating an error

    - All values are 0 (no error) or 1 (error)

`SPEED`:

    - FLOAT64

    - Mean vehicle speed (km/h) in the aggregation time-interval

    - Good values are non-negative, while bad values are -1.0

`ARIMA_FLOW`:

    - FLOAT64

    - ARIMA-smoothed flow (veh/hour)

    - Good values are non-negative, while bad values are -1.0

`ARIMA_OCCUPANCY`:

    - FLOAT64

    - ARIMA-smoothed occupancy

    - Good values are in the range 0.0 to 1.0 inclusive, while bad values are -1.0

`ARIMA_SPEED`:

    - FLOAT64

    - ARIMA-smoothed mean vehicle speed (km/h) in the aggregation time-interval

    - Good values are non-negative, while bad values are -1.0