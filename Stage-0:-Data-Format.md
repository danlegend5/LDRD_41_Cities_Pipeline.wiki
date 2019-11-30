- The data on the loop detector locations and their corresponding link roads are stored in FITS binary table files with names of the form:

    `<config.output_dir>/s0.Loop.Detector.Locations/detectors.<COUNTRY>.<CITY>.fits`

    There are 41 files, with a total of 23,767 rows, of which **23,766 are unique**. In each file, the rows are sorted by LATITUDE. The columns in each file are as follows:

    `DETECTOR_ID`:

        - STRING

        - Detector ID [only characters in the set {'_', '-', '+', '0', ..., '9', 'a', ..., 'z', 'A', ..., 'Z'}].

    `LONGITUDE` - FLOAT64 - (deg) = The longitude of the loop detector [acceptable range -180 to 180; actual range -118.303 to 145.080].
