- The data on the loop detector locations and their corresponding link roads are stored in FITS binary table files with names of the form:

    `<config.output_dir>/s1.Loop.Detector.Locations/detectors.<DATA_SOURCE>.<COUNTRY>.<CITY>.fits`

    where <DATA_SOURCE> is one of 'LD.Flow.LD.Occupancy', 'LD.Flow.LD.Speed', or 'LD.Flow.BT.Speed'. There are **37??? files**, with a total of **17,040??? rows, each corresponding to a unique loop detector**. In each file, the rows are sorted by `LATITUDE`. Loop detectors were rejected at stage 1 for the following reasons:

    (i) `POSITION` < 0 (45??? loop detectors rejected)

    (ii) `ROAD_CLASS` in the set {'cycleway', 'footway', 'other', 'path', 'pedestrian'} (216??? loop detectors rejected)

    (iii) `NLANES` <= 0 (4??? loop detectors rejected)

    (iv) Ambiguous rows with duplicated "`CITY` + `DETECTOR_ID`" values (2??? loop detectors rejected)

    (v) The corresponding raw loop detector measurements file does not exist (127??? loop detectors rejected)

    (vi) All of the loop detector measurements have a bad `DATE` or `INTERVAL_START` value (2??? loop detectors rejected)

    (vii) All of the loop detector measurements are flagged with `ERROR_FLAG` = 1 (6,331??? loop detectors rejected)

    The columns in each file are as follows:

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