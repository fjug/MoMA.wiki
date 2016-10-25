The following example data sets are available for download to show for which kind of image data MoMA was made. If your image data appears different and you would like to know how to utilize MoMA for its analysis, just [contact us](mailto:jug@mpi-cbg.de)!

# MoMA single growth channel image data
 * [MoMA example dataset](datasets/MoMA_example.tar.gz) (200 time points, 2 channels, single growth channel, 59MB) 
 run MoMA as explained here: [Running MoMA from the command line](Running MoMA from the command line)
```
java -jar MotherMachine_0.10.0.jar -c 2 -i /full/path/to/MoMA_example.tar.gz
```

# Moma raw data example for preprocessing
 * [moma_preprocess example dataset](datasets/MoMA_preproc_example.tar.gz) (40 time points, 2 channels, raw data, 127MB)  
 run the preprocessing as explained here: [Preprocessing From The Command Line](Preprocessing From The Command Line)
```
java -jar MMPreprocess_0.10.0.jar -c 2 -i /full/path/to/MoMA_preproc_example.tar.gz
```


NB: we intentionally provide a dataset which is tilted to illustrate how `moma_preprocess` straightens the growth channels orientation.

<!--
# Example of preprocessing from the command line
 * [raw Micro-Manager dataset](datasets/) ()
-->
