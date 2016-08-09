# Overview
We expect you have image data acquired with your Mother Machine. If a single time point looks anything like the sample image below we are in business.

![example raw image](https://github.com/fjug/MoMA/wiki/images/example_raw_frame_SMALL.png)

For a given image sequence of this king, each growth channel is analyzed independently. For that matter we need to align the growth channels vertically, determine their precise locations, and crop them out of the original data. The sum of these steps we call the 'Preprocessing'.