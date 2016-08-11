# Overview
We expect you have image data acquired with your Mother Machine. If a single time point looks anything like the sample image below and the individual frames of you image sequence are well aligned ([registered](https://github.com/fjug/MoMA/wiki/Step-1:-Image-Registration)), we are in business.

![example raw image](https://github.com/fjug/MoMA/wiki/images/example_raw_frame_SMALL.png)

For a given image sequence of this kind, each growth channel is analyzed independently. For that matter we need to align the growth channels vertically, determine their precise locations, and crop them out of the original data. The sum of these steps we call the 'Preprocessing'.
The output of this step will be a sequence of image stacks, each containing all available time points and color channels for one of the growth channels.


# Prerequisites
Download [mmpreprocess_0.9.jar](https://db.tt/XvsPdWCt).<br>
Download [utility bash script](https://db.tt/cpZjwHTU).
*Note:* mmpreprocess requires version 1.7 or higher of the Java Runtime Environment.

- `mmpreprocess` downloaded and executable on your computer (PATH variable extended so you can run it from everywhere; environment variable MMPRE_HOME needs to point to the location you've downloaded the jar file to.)
- The images need to be rotated such that the central channel (main channel) is on top.
- To ensure perfect results, images need to be cropped such that the edge of the main channel is the uppermost bright object in the image. (See the example image above as an example.)
- All growth channels need to be visible in all time points (growth channels are not drifting in or out of the field of view over time!).
- In case you want to run the preprocessing pipeline on a cluster: `xvfb-run` needs to be installed there.  
- The `moma_preproc` script needs to be copied to the `preprocessing` folder. It has to be made executable (`chmod +x moma_preproc`).

#### Example launch line (using the utility bash script):

`mmpreprocess -i /absolute/folder/name/20150408_glu_pos0_preproc_ready/ -c 2`

# Step by step 

0. open images in Fiji, manually create a ROI including only the growth channels area for each position, save each ROI in a dedicated file. The portion of the picture outside the ROI will be cut once registration is done. 
1. run the `moma_preproc` bash script from the command line with the appropriate arguments, for instance:
`moma_preproc -i raw_image_path -o output_folder -p pos_name -x roi_path -r 180`

## Some technical details
Before cutting growth channels, several setup-dependent steps must be run in ImageJ/Fiji:

-   load raw images using Bio-formats
-   register stacks using HyperStackReg
-   (crop growth channel regions)
-   (rotate images to have growth channel exits facing upward)
-   save as image sequence (that mmpreprocess can read)

Because neither ImageJ nor Bio-Formats handle multi-positions datasets, they are usually loaded as several "series" of a given dataset. Hence the path to the dataset is the same for all positions even if it's split over several files (usually the path to the first file), the name of the position is passed as another argument.

All these steps are put together in a macro (mm\_preproc.ijm) which takes arguments with the following syntax: *Arg_flag1__value1__ArgSep__Arg_flag2__value2__ArgSep__…* (this awful syntax comes from bash incompatibility with special chars such as : or ;) and supports the following flags:

-   **i:** path of raw image to analyze
-   **o:** path of folder to use for output
-   **p:** name of the position to be loaded
-   **x:** path of cropping ROI for this position
-   **r:** rotation angle (in [180, 90, -90, 270]; optional)
-   **c:** new order of channels (e.g. `21`; optional)