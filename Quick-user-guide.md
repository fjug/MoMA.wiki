This quick user guide gives a short guide through how to run the MoMA Fiji plugins in order to process your data.

# Data organisation
Assuming you used your Microscope to acquire a series of images showing the mother machine as a time series. Every image should only contain a single 2D image. Thus, if you acquired two colour channels, there should be two image files per time frame. The files should all be located in one folder. Filenames should contain the sequence _tx_ty.tif, where x corresponds to the time frame number and y corresponds to the channel number. Both x and y must include leading zeros so that the numbers always have 4 digits. An example folder may look like that:

![](https://github.com/fjug/MoMA/wiki/images/moma_data_preparation.png)

 