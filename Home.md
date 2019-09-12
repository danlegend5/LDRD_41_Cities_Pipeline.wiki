Welcome to the wiki for the **Loop Detector Data Analysis MFD Project 1** pipeline.

To run this pipeline, you will need:

- Python 3.7.3 (with: astropy 3.2.1)

- The data on the loop detector locations, associated roads, and the underlying transport network. Please contact us for access.

Clone the repository into a destination directory `<dir>` of your choice.

Edit the file `<dir>/ldda_mfd_project1/config/bashrc` by inserting the destination directory `<dir>` into the line:

`export PYTHONPATH="<dir>:$PYTHONPATH"`

Edit the file `<dir>/ldda_mfd_project1/config/config.py` to set the parameters as appropriate (e.g. input and output directories).

Add the following line to your `.bashrc` file in your home directory:

`source <dir>/ldda_mfd_project1/config/bashrc`