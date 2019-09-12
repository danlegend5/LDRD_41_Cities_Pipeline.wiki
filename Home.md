Welcome to the wiki for the **Loop Detector Data Analysis MFD Project 1** pipeline.

### Requirements ###

To run this pipeline, you will need:

- `Python 3.7.3` (with packages: `astropy 3.2.1`, `numpy 1.16.4`)

- The data on the loop detector locations, associated roads, and the underlying transport network. Please contact us for access.

### Installation And Configuration ###

(i) Clone the repository into a destination directory `<dir>/LDDA_MFD_Project1_Pipeline` of your choice.

(ii) Edit the file `<dir>/LDDA_MFD_Project1_Pipeline/config/bashrc` by inserting the destination directory `<dir>` into the line:

`export PYTHONPATH="<dir>:$PYTHONPATH"`

(iii) Edit the file `<dir>/LDDA_MFD_Project1_Pipeline/config/config.py` to set the parameters as appropriate (e.g. the input and output directories).

(iv) Add the following line to your `.bashrc` file in your home directory:

`source <dir>/LDDA_MFD_Project1_Pipeline/config/bashrc`

(v) Source the `.bashrc` file in your home directory for the change to have effect:

`source .bashrc`

### Running The Pipeline ###

To run each stage of the pipeline, from within the directory `<dir>/LDDA_MFD_Project1_Pipeline`, issue the following commands in order:

`./s0_import_and_organise_data.py`

Note that a description of each stage is available in each script file.