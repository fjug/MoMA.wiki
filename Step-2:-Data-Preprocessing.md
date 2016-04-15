# Data Preprocessing (find and crop growth channels)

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