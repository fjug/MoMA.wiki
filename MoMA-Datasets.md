The following example data sets are available for download to show for which kind of image data MoMA was made. If your image data appears different and you would like to know how to utilize MoMA for its analysis, just [contact us](mailto:jug@mpi-cbg.de)!

# Moma raw data example for running the MoMA application
 * [moma_preprocess example dataset](datasets/MoMA_preproc_example.tar.gz) (10 time points, 2 channels, raw data, 33MB) 
   * Unpack this archive and enter the folder location in the dialog when running the MoMA application, as explained in the **[Quick user guide](Quick user guide)**
   * Alternatively, you may run the preprocessing as explained here: [Preprocessing From The Command Line](Preprocessing From The Command Line)
```
java -jar MMPreprocess_0.10.0.jar -c 2 -i /full/path/to/MoMA_preproc_example
```


NB: we intentionally provide a dataset which is tilted to illustrate how `moma_preprocess` straightens the growth channels orientation.

<!--
# Example of preprocessing from the command line
 * [raw Micro-Manager dataset](datasets/) ()
-->
