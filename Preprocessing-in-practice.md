# Overview
For a given experiment, each position is analysed independently. A bash script is executed with the relevant arguments to run the preprocessing.

# Prerequisites
- Fiji with the HyperStackReg plugin installed (simply copy HyperStackReg.jar to the plugins/ directory inside Fiji's directory). A link to the executable named `fiji` must be found in your PATH. NB: we recommend using a dedicated fiji version and update it with caution (breaking changes used to be regularly introduced in automatic Fiji updates).
- `mmpreprocess` (with its location specified in your PATH, as well as the necessary MMPRE_HOME environment variable)
- `xvfb-run` (only to run from the command line; ) 
- copy the `moma_preproc` script to the `Preprocessing` folder and make it executable (`chmod +x moma_preproc`)

# Step by step 

0. open images in Fiji, manually create a ROI including only the growth channels area for each position, save each ROI in a dedicated file. The portion of the picture outside the ROI will be cut once registration is done. 
1. run the `moma_preproc` bash script from the command line with the appropriate arguments, for instance:
`moma_preproc -i raw_image_path -o output_folder -p pos_name -x roi_path -r 180`


# More technical notes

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
