- The data on the loop detector locations and their corresponding link roads are stored in FITS binary table files with names of the form:

    `<config.output_dir>/s0.Loop.Detector.Locations/detectors.<COUNTRY>.<CITY>.fits`

    There are **41 files**, with a total of 23,767 rows, of which **23,766 correspond to unique loop detectors**. In each file, the rows are sorted by `LATITUDE`. The columns in each file are as follows:

    `DETECTOR_ID`:

        - STRING

        - Detector ID

        - Only characters from the set: {'_', '-', '+', '0', ..., '9', 'a', ..., 'z', 'A', ..., 'Z'}

    `LONGITUDE`:

        - FLOAT64

        - Longitude (deg) of the loop detector

        - Acceptable range: -180.0 to 180.0

        - Actual range: -118.303 to 145.080 [No bad values]

    `LATITUDE`:

        - FLOAT64

        - Latitude (deg) of the loop detector

        - Acceptable range: -90.0 to 90.0

        - Actual range: -37.87 to 54.70 [No bad values]

    `LENGTH`:

        - FLOAT64

        - Length (km) of the corresponding link road

        - Acceptable range: positive

        - Actual range: 0.00719 to 16.684 [No bad values]

    `POSITION`:

        - FLOAT64

        - Loop detector location as a distance (km) from the downstream intersection

        - Acceptable range: non-negative

        - Actual range: 0.0 to 6.67 [Bad values = -1.0]

    `ROAD_CLASS`:

        - STRING

        - Classification of the corresponding link road (from Open Street Maps)

    `SPEED_LIMIT`:

        - FLOAT64

        - Speed limit (km/h) of the corresponding link road (from Open Street Maps)

        - Acceptable range: positive

        - Actual range: 17.6 to 100.0 [Bad values = -1.0]

    `NLANES`:

        - INT32

        - Number of lanes covered by the loop detector

        - Acceptable range: positive

        - Actual range: 1 to 9 [Bad values = -1]

    `LINK_ID`:

        - INT32

        - An ID number for the corresponding link road

        - Acceptable range: non-negative

        - Actual range: 0 to 5268 [Bad values = -1]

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

- The data on the loop detector measurements (raw) are stored in FITS binary table files with names of the form:

    `<config.output_dir>/s0.Loop.Detector.Measurements.Raw/<COUNTRY>/<CITY>/<DETECTOR_ID>/measurements.raw.<COUNTRY>.<CITY>.<DETECTOR_ID>.fits`

    There are **23,774 files**, with a total of **289,012,554 rows** (all unique). For a specific "`CITY` + `DETECTOR_ID`" (i.e. for a specific file), any rows with duplicated "`DATE` + `INTERVAL_START`" entries are flagged with "`ERROR_FLAG` = 1". In each file, the rows are sorted by `DATE` and then `INTERVAL_START`. The columns in each file are as follows:

    `DATE`:

        - STRING

        - Date (YYYY-MM-DD) on which the measurement was taken (local time)

        - Actual range: 2008-05-16 to 2018-06-30 [Bad values = 0000-00-00]

    `INTERVAL_START`:

        - INT32

        - Time at the start of the aggregation time-interval (seconds after midnight local time)

        - Acceptable range: non-negative

        - Actual range: 0 to 86400 [Bad values = -1]

    `FLOW`:

        - FLOAT64

        - Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow)

        - Acceptable range: non-negative

        - Bad values = -1.0

    `OCCUPANCY`:

        - FLOAT64

        - Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy)

        - Acceptable range: 0.0 to 1.0

        - Actual range: 0.0 to 1.0 [Bad values = -1.0]

    `ERROR_FLAG`:

        - INT32

        - Flag indicating an error

        - Acceptable values: 0 (no error) or 1 (error)

    `SPEED`:

        - FLOAT64

        - Average vehicle speed (km/h) in the aggregation time-interval

        - Acceptable range: non-negative

        - Bad values = -1.0

- The data on the loop detector measurements (ARIMA) are stored in FITS binary table files with names of the form:

    `<config.output_dir>/s0.Loop.Detector.Measurements.ARIMA/<COUNTRY>/<CITY>/<DETECTOR_ID>/measurements.ARIMA.<COUNTRY>.<CITY>.<DETECTOR_ID>.fits`

    There are **21,083 files**, with a total of **240,177,471 rows** (all unique). For a specific "`CITY` + `DETECTOR_ID`" (i.e. for a specific file), any rows with duplicated "`DATE` + `INTERVAL_START`" entries are flagged with "`ERROR_FLAG` = 1". In each file, the rows are sorted by `DATE` and then `INTERVAL_START`. The columns in each file are as follows:

    `DATE`:

        - STRING

        - Date (YYYY-MM-DD) on which the measurement was taken (local time)

        - Bad values = 0000-00-00

    `INTERVAL_START`:

        - INT32

        - Time at the start of the aggregation time-interval (seconds after midnight local time)

        - Acceptable range: non-negative

        - Bad values = -1

    `FLOW`:

        - FLOAT64

        - Vehicle count in the aggregation time-interval scaled to 1 hour (veh/hour; flow)

        - Acceptable range: non-negative

        - Bad values = -1.0

    `OCCUPANCY`:

        - FLOAT64

        - Fraction of time in the aggregation time-interval that the loop detector is occupied (occupancy)

        - Acceptable range: 0.0 to 1.0

        - Bad values = -1.0

    `ERROR_FLAG`:

        - INT32

        - Flag indicating an error

        - Acceptable values: 0 (no error) or 1 (error)

    `SPEED`:

        - FLOAT64

        - Average vehicle speed (km/h) in the aggregation time-interval

        - Acceptable range: non-negative

        - Bad values = -1.0

    `ARIMA_FLOW`:

        - FLOAT64

        - ARIMA-smoothed flow (veh/hour)

        - Acceptable range: non-negative

        - Bad values = -1.0

    `ARIMA_OCCUPANCY`:

        - FLOAT64

        - ARIMA-smoothed occupancy

        - Acceptable range: 0.0 to 1.0

        - Bad values = -1.0

    `ARIMA_SPEED`:

        - FLOAT64

        - ARIMA-smoothed average vehicle speed (km/h) in the aggregation time-interval

        - Acceptable range: non-negative

        - Bad values = -1.0