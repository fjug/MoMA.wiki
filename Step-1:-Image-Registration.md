# The Registration Procedure

Countless registration modules exist, and we did not intend to add yet another one. Still, the task is to register a Hyperstack (XYCT) such that one of the existing channels is used for registration and all other channels get transformed according to the computed transformation.

The ImageJ-plugin [StackReg](http://bigwww.epfl.ch/thevenaz/stackreg/) by Philippe Thévenaz and Michael Unser turned out to work perfectly fine, except that it cannot register Hyperstacks. Therefore we made the necessary modifications.

[Download the ImageJ/Fiji plugin here.](https://www.dropbox.com/s/u1q0subrf02d9hh/HyperStackReg_-1.0.0.jar?dl=0)

## How To Use HyperStackReg

  * Open your data as HyperStack.
  * Navigate to any image plane and start the plugin. The 2d image slice visible when the plugin is launched will be 
    used as initial reference for registration.
    - If you have a virtual stack opened the plugin will ask you for a place on your disk and save all registered 
      slices to this folder.
    - The checkbox 'floating target' which is checked by default causes the target frame to always be the last source 
      frame. Otherwise all slices will be registered to the same, currently shown slice.
  * Registration will only be performed on the channel index of the reference image. All other channels will be 
    transformed according to the computed registration on the reference channel.

*Disclaimer:* we did only test 'HyperStackReg' with 16bit multi-channel images. If you happen to find a bug or see that also other image types work well... please [let us know](mailto:jug@mpi-cbg.de)!