Updated install guides, using current package releases and removing references to incomplete files.

This install guide should enable scripts to run on MacOSX.

# Complete Installation guide

_Note:_ The following procedures are not neccessary for running MoMA inside Fiji. These steps are only recommended to be performed by advanced users requiring command line functionality.

1. To run MoMAs command line tools, you need either Java 8 Development Kit or Runtime Environment installed on your computer. Note: Oracle now has a stricter license agreement. Can alternatively use OpenJDK. 

Use following commands or links to download appropriate software.
* [Download Java 8 JDK](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (Development Kit)
* [Download Java 8 JRE](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) (Runtime Environment)
* To use Open JDK, in command line type: `brew cask install adoptopenjdk`

2. Download [MMPreprocess](https://sites.imagej.net/MoMA/plugins/MMPreprocess_-1.2.jar-20170612121927) and [MotherMachine_-0.10.9.jar](https://sites.imagej.net/MoMA/plugins/MotherMachine_-0.10.9.jar-20170501231000)


# Running Preprocessing from Command Line


# Running MoMA from Command Line


# Current Issues:

Gurobi65 is not found when trying to run mmheadless. We believe the core of this issue lies in the fact that the MotherMachine-xx.jar file is specifically looking for Gurobi065, which is no longer available. The oldest available version is Gurobi702, it works well with the interactive Fiji version. Just need the .jar file to be able to point to a different Gurobi version. Need source code to enable this.

# Changes Made:
Basic changes that were applied to some files to make work on MacOSX.
1. 

# TODO:

1. Update Arg Parsing to take in an indiscriminate number of arguments in any order