# Overview
We expect you have image data acquired with your Mother Machine. If a single time point looks anything like the sample image below and the individual frames of you image sequence are well aligned ([registered](https://github.com/fjug/MoMA/wiki/Step-1:-Image-Registration)), we are in business.

![example raw image](https://github.com/fjug/MoMA/wiki/images/example_raw_frame_SMALL.png)

For a given image sequence of this kind, each growth channel is analyzed independently. For that matter we need to align the growth channels vertically, determine their precise locations, and crop them out of the original data. The sum of these steps we call the 'Preprocessing'.

# Data Preprocessing

After the raw data is registered it must be prepared for tracking. This mostly means to rotate raw images to be perfectly level, remove uneven background (not done in fluorescent channels), and to detect and extract all GrowthLines. The output is a sequence of image stacks, each containing all available time points and channels for one of the GrowthLines.

*Note:* in order for the preprocessing to work, be sure that your dataset is sound with respect to the following requirements:
  * The images are rotated such that the central channel  (main channel) is on top.
  * The images are cropped such that the first truly bright area in each pixel column is the central channel (main channel).
  * All GrowthLines are visible in all time points (GrowthLines are not drifting in or out over time!).

## Using `mmpreprocess`

Download [mmpreprocess_0.9.jar](https://db.tt/XvsPdWCt).<br>
Download [utility bash script](https://db.tt/cpZjwHTU).

*Note:* mmpreprocess requires version 1.7 or higher of the Java Runtime Environment.

#### Example launch line (using the utility bash script):

`mmpreprocess -i /absolute/folder/name/20150408_glu_pos0_preproc_ready/ -c 2`


# Prerequisites
- Fiji with the HyperStackReg plugin installed (see Step 1 for installation details).
- `mmpreprocess` (with its location specified in your PATH, as well as the necessary MMPRE_HOME environment variable)
- `xvfb-run` (this is only required if you plan to run the preprocessing on a cluster) 
- copy the `moma_preproc` script to the `Preprocessing` folder and make it executable (`chmod +x moma_preproc`)

# Step by step 

0. open images in Fiji, manually create a ROI including only the growth channels area for each position, save each ROI in a dedicated file. The portion of the picture outside the ROI will be cut once registration is done. 
1. run the `moma_preproc` bash script from the command line with the appropriate arguments, for instance:
`moma_preproc -i raw_image_path -o output_folder -p pos_name -x roi_path -r 180`



# Some potentially useful technical details

Before cutting growth channels, several setup-dependent steps must be run in ImageJ/Fiji:

-   load raw images using Bio-formats
-   register stacks using HyperStackReg
-   (crop growth lane regions)
-   (rotate images to have growth lane exits facing upward)
-   save as image sequence (that mmpreprocess can read)

Because neither ImageJ nor Bio-Formats handle multi-positions datasets, they are usually loaded as several "series" of a given dataset. Hence the path to the dataset is the same for all positions even if it's split over several files (usually the path to the first file), the name of the position is passed as another argument.

All these steps are put together in a macro (mm\_preproc.ijm) which takes arguments with the following syntax: *Arg_flag1__value1__ArgSep__Arg_flag2__value2__ArgSep__…* (this awful syntax comes from bash incompatibility with special chars such as : or ;) and supports the following flags:

-   **i:** path of raw image to analyze
-   **o:** path of folder to use for output
-   **p:** name of the position to be loaded
-   **x:** path of cropping ROI for this position
-   **r:** rotation angle (in [180, 90, -90, 270]; optional)
-   **c:** new order of channels (e.g. `21`; optional)