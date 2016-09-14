In its current form, MoMA is primarily designed to find the correct lineage in a dataset. Still it is possible to estimate the cell length and the overall fluorescence rather precisely from its raw output. Noticeably, the fluorescence estimate provided here assumes uniform intensity over the cell and relatively small fluctuations between neighboring cells in a growth channel.

Download [moma_refine_size_and_fluo.pl](scripts/moma_refine_size_and_fluo.pl).  

# Prerequisites
- perl executable on your computer.

# How to use postprocess MoMA's results

- Export the results of one growth lane (including the pixels intensities: you have to check the corresponding box in the "Data export setup" dialog).
- run `perl path/to/moma_refine_size_and_fluo.pl path/to/ExportedResults_basename.csv`

This will produce a text file named `ExportedResults_basename.refined` with the following format:

- one line starting with `>CELL …` for each cell, giving the following variables:
    + lane_ID: unique identifier of the growth channel
    + cell_ID: unique identifier of the cell
    + parent_ID: cell_ID of the mother cell
    + daughter-type: the position of the cell at division (`BOTTOM` or `TOP`)
    + first-frame: the index of the frame at which the cell was born
    + last-frame: the index of the frame at which the cell has divided
    + type_of_end: the event causing the cell's time series to terminate (`div`, `exit`, or `eod` for **e**nd **o**f **d**ata)
    + genealogy: a unique identifier based on the cell's genealogy
- this initial line is followed by a series of lines (one per frame) with the following variables:
    + frame	
    + vertical_top: vertical coordinate of the top of the cell
    + vertical_botom: vertical coordinate of the bottom of the cell
    + cell_num_in_lane: position index of the cell (from the open end of the growth )
    + total_cell_in_lane: total number of cells in the growth channel at this frame
    + length: cell length (in pixels)
    + fluo_background: the total fluorescence intensity of the background
    + fluo_amplitude: the total fluorescence intensity of the cell
    + touch_bottom: indicates whether the cells is touching the closed end of the growth channel (if yes another heuristic is used for the refined length estimation)

Here is an excerpt of such a file:

```
#CELL lane_ID	cell_ID	 parent_ID	daughter-type	first-frame	last-frame	type_of_end	genealogy
#frame	vertical_top	vertical_botom	cell_num_in_lane	total_cell_in_lane	length(pixel)	fluo_background	fluo_amplitude	touch_bottom
>CELL pos_6_GL_27	0	-1	CELL#1	0	6	div	0:1
0	281	319	3	3	32.1	16560.8386246332	26379.3310890629	1
1	280	319	3	3	34.1	16979.4359514117	26637.1216341703	1
2	280	319	3	3	33.1	17025.7409834603	24777.5268994007	1
3	279	319	3	3	33.1	17095.0270441332	25844.4739711278	1
4	277	319	3	3	35.1	17686.8037834208	26406.4818704997	1
5	275	319	3	3	38.1	18338.9736208883	26921.6980526118	1
6	274	319	3	3	40.1	18849.625491207	27348.3634027872	1
>CELL pos_6_GL_27	1	-1	CELL#2	0	8	div	1:2
0	243	279	2	3	33.1	17549.2285170534	24244.641343116	0
1	239	278	2	3	37.1	18916.3953509457	25226.5483065249	0
2	237	278	2	3	39.1	19759.9393679303	25566.6591527504	0
3	235	277	2	3	41.1	19809.9858127381	24766.5360877434	0
>CELL pos_6_GL_27	3	0	BOTTOM	7	30	div	0:1B
7	295	319	4	4	18.1	9388.92764031885	15700.148591522	1
8	296	319	5	5	18.1	8881.2003683501	15559.4131846892	1
```

