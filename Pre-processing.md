We expect you have image data acquired with your Mother Machine. If a single time point looks anything like the sample image below, we are in business.

![example raw image](https://github.com/fjug/MoMA/wiki/images/example_raw_frame_SMALL.png)

For a given image sequence of this kind, each growth channel is analyzed independently. For that matter we need to

1. align (["register"](Image Registration)) all frames of your image sequence
1. [extract each growth channel as an independent dataset](Growth Channel Separation) that can be processed by MoMA

The output of the pre-processing will be a sequence of image stacks, each containing all available time points and color channels for one of the growth channels.

Once you have installed the tools above and if you wish to analyse several datasets and/or large ones, you can automate the preprocessing [from the command line](Preprocessing From The Command Line).
