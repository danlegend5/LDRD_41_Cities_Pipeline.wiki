- The data on the loop detector locations and their corresponding link roads are stored in FITS binary table files with names of the form:

    `<config.output_dir>/s0.Loop.Detector.Locations/detectors.<COUNTRY>.<CITY>.fits`

    There are 41 files, with a total of 23,767 rows, of which **23,766 are unique**. In each file, the rows are sorted by LATITUDE. The columns in each file are as follows:

    `DETECTOR_ID`:

        - STRING

        - Detector ID

        - Only characters from the set: {'_', '-', '+', '0', ..., '9', 'a', ..., 'z', 'A', ..., 'Z'}

    `LONGITUDE`:

        - FLOAT64

        - The longitude (deg) of the loop detector

        - Acceptable range: -180 to 180

        - Actual range: -118.303 to 145.080 [No bad values]

    `LATITUDE`:

        - FLOAT64

        - The latitude (deg) of the loop detector

        - Acceptable range: -90 to 90

        - Actual range: -37.87 to 54.70 [No bad values]

    `LENGTH`:

        - FLOAT64

        - The length (km) of the corresponding link road

        - Acceptable range: positive

        - Actual range: 0.00719 to 16.684 [No bad values]

    `POSITION`:

        - FLOAT64

        - Loop detector location as a distance (km) from the downstream intersection.

        - Acceptable range: non-negative

        - Actual range: 0.0 to 6.67 [Bad values = -1.0]

    `ROAD_CLASS`:

        - STRING

        - Classification of the road where the loop detector is located

        - Acceptable values: various

    `SPEED_LIMIT`:

        - FLOAT64

        - Speed limit (km/h) of the road where the loop detector is located, as taken from Open Street Maps

        - Acceptable range: positive

        - Actual range: 17.6 to 100.0 [Bad values = -1.0]

    `NLANES`:

        - INT32

        - Number of lanes covered by the loop detector

        - Acceptable range: positive

        - Actual range: 1 to 9 [Bad values = -1]

    `LINK_ID`:

        - INT32

        - An ID number for the road where the loop detector is located

        - Acceptable range: non-negative

        - Actual range: 0 to 5268 [Bad values = -1]

    `LINK_PTS_LONGITUDE`:

        - FLOAT64 100-vector

        - The longitudes (deg) of the points mapping out the link road

        - Acceptable range: -180 to 180

    `LINK_PTS_LATITUDE`:

        - FLOAT64 100-vector

        - The latitudes (deg) of the points mapping out the link road

        - Acceptable range: -180 to 180

    `LINK_PTS_FLAG`:

        - INT32 100-vector

        - Vector of flags indicating which points map out the link road [0 = Ignore; 1 = Point on the link road]

        - The order of the points is from the beginning to the end of the vector