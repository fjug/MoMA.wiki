To help users test that MoMA and its preprocesing tools are installed correctly, we provide sample datasets.

# MoMA example
 * [MoMA example dataset](datasets/MoMA_example.tar.gz) (200 time points, 2 channels, single growth channel, 59MB) 
 run MoMA with `moma -c 2 -i /full/path/to/MoMA_example.tar.gz`

# `moma_preprocess` example
 * [moma_preprocess example dataset](datasets/MoMA_preproc_example.tar.gz) (40 time points, 2 channels, raw data, 127MB)  
 run MoMA with `moma_preprocess -c 2 -i /full/path/to/MoMA_preproc_example.tar.gz`

NB: we intentionally provide a dataset which is tilted to illustrate how `moma_preprocess` straightens the growth channels orientation.

<!--
# Example of preprocessing from the command line
 * [raw Micro-Manager dataset](datasets/) ()
-->
