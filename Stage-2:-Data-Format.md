The data on the **loop detector locations** and their corresponding link roads are stored in FITS binary table files with names of the form:

`<config.output_dir>/s2.Loop.Detector.Data/detectors.<DATA_SOURCE>.<COUNTRY>.<CITY>.fits`

where `DATA_SOURCE` is one of 'LD.Flow.LD.Occupancy', 'LD.Flow.LD.Speed', or 'LD.Flow.LD.Occupancy.LD.Speed'. There are **38 files**, with a total of **17,068 rows, each corresponding to a unique loop detector**. In each file, the rows are sorted by `LATITUDE`. The columns in each file are as follows:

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
