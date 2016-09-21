Because each growth channel is analyzed independently in MoMA, a raw sequence of images similar to the one shown below needs to be processed so as to prepare a series of image stacks, each containing all available time points and color channels for one of the growth channels.

![example raw image](https://github.com/fjug/MoMA/wiki/images/example_raw_frame_SMALL.png)

For that matter we need to align the growth channels vertically, determine their precise locations, and crop them out of the original data. We provide a standalone Java program `moma_preprocess` serving this purpose.

Download [moma_preprocess_0.9.jar](jars/moma_preprocess_0.9.jar).  
Download [utility bash script](scripts/moma_preprocess) `moma_preprocess`.  
*Note:* `moma_preprocess` requires version 1.7 or higher of the Java Runtime Environment.


# Prerequisites
- `moma_preprocess` downloaded and executable on your computer (PATH variable extended so you can run it from everywhere; environment variable MMPRE_HOME needs to point to the location you've downloaded the jar file to.)
- file format and naming xxx
- The images need to be rotated such that the central channel (main channel) is on top.
- To ensure perfect results, images need to be cropped such that the edge of the main channel is the uppermost bright object in the image. <!-- (See the example image above as an example.) -->
- All growth channels need to be visible in all time points (growth channels are not drifting in or out of the field of view over time!).

# How to use `moma_preprocess`

Example launch line (using the utility bash script): \
`moma_preprocess -i /absolute/path/to/raw/data/directory/ -c 2`

By default, `moma_preprocess` produces a folder named `output` inside the input folder.

The following arguments can be used:

```
 -i,--infolder <arg>         (required) folder to read data from
 -c,--channels <arg>         (required) number of channels to be loaded and analyzed.
 -bn,--bright_numbers        use this option if the numbers below the GLs
                             happen to be by far the brightest objects.
 -cmin,--min_channel <arg>   the smallest channel index (usually 0 or 1,
                             default is 1).
 -help                       print this message
 -o,--outfolder <arg>        folder to write preprocessed data to (equals
                             infolder if not given)
 -tmax,--max_time <arg>      last time-point to be processed
 -tmin,--min_time <arg>      first time-point to be processed
 ```
 