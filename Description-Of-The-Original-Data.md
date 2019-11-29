- The original data come from the publication "[Understanding traffic capacity of urban networks](https://www.nature.com/articles/s41598-019-51539-5)" by Loder et al. (2019), except for the extra one year of data on Zurich covering 2017 to 2018.

- The document `spatial_data_preparation_description.docx` (from June 2017) describes how: (i) the raw traffic measurements were converted to time-interval aggregated data, (ii) the loop detector locations and corresponding lane coverage/links were prepared, and (iii) the underlying network data were prepared.

- The data on the loop detector locations is stored in the file `detectors.csv`. This file has data on 23,767 detectors with one line per detector. There are 23,766 **unique** "city + detector ID" entries. The columns in this file are:

    `detid` = The detector ID

    `length` = The length of the associated link (km) [always positive; range 0.007 to 16.684]
