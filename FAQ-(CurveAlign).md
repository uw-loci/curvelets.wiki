# Frequently Asked Questions about CurveAlign
## Q1: What is the difference between CT-FIRE and CurveAlign?
These two programs were developed with complementary but different main goals. CurveAlign was developed first and had the main goal of quantifying all fiber angles within a region of interest relative to a user defined boundary be it a straight line or a tumor boundary. As our research grew in investigating the role of collagen in cancer progression and invasion we wanted to investigate how individual fiber parameters could influence cancer and other diseases. Out of this need came the development of CT-FIRE to analyze individual fiber metrics such as length, width, angle, and curvature. Besides the relative angle quantification with respect to the boundary, the current version of CurveAlign can be used to extract other collagen fiber features, such as localized fiber density, fiber alignment, and the spatial relationship between fiber and the associated boundary. In addition, the extracted individual fibers extracted by CT-FIRE can be imported into the CurveAlign for additional feature extraction mentioned above. We have plans to integrate these programs further. **For now, CurveAlign should be used for bulk assessment of collagen features including alignment/density and CT-FIRE for individual fiber quantification.**
## Q2: How do I use CurveAlign?
The manual including a number of tutorials is a good start point for learning the basics of CurveAlign.
## Q3: How do I manually draw a boundary in CurveAlign V4.0?
From CurveAign Version 4.0 on, there is a separate button named "BD Creation" to launch the functions to manually or automatically create the boundary. tiff boundary is commonly used as the "Boundary Method" in CurveAlign V4.0. The steps to manually create the tiff boundary file are briefly listed below:
1. Load one or multiple images into CurveAlign ;
1. Choose the image to work on if multiple images are loaded;
1. Click the "BD Creation" button, and in the prompted dialog window, choose the default option, i.e., "Manual Mask", then in the consequent dialog window, choose the default option,i.e., "freehand mode";
1. Follow the instructions/message displayed in the message window highlighted in green at the bottom of the main GUI to start and finish the boundary creation. For the freehand mode, you can click any point in the image, and then drag to draw each boundary.
1. When boundary creation is done, the corresponding mask will be automatically saved in a subfolder named "CA_Boundary" with the correct file name for later CurveAlign analysis.
1. To draw boundary for another image loaded, repeat the above steps 2-5. In step (3), all the options are set to be identical for all the loaded images and only need to choose for the first image.
1. To be noted, the above procedure is used for directly drawing boundaries on the image e.g. SHG image to be analyzed. If you need to draw boundaries from other images/channels or using other tools such as Fiji, make sure the created boundary file follows the correct naming convention and is saved in the correct folder. You can check the manual for details.
##  Q4: What  are the definitions for orientation and alignment?
1. Orientation based on a relative angle(angle between a fiber and its nearest boundary)  when there is a boundary involved, unit is in degrees, ranging from 0-90 degrees. It is the mean value of the relative angles of the fibers with respect to the nearest boundaries.
1. Orientation based on an absolute angle(angle between fiber and horizontal axis)  when there is no boundary involved, unit is in degrees, ranging from 0-180 degrees. It is the mean orientation calculated by circular statistics. Specifically, angles are multiplied by 2 first to be converted to [0 360] range to make the angles circular, then calculate the mean value of the circular angles, lastly, the mean value is divided by 2 to yield the orientation.
1. Alignment is defined as the mean resultant vector length in circular statistics, ranging from 0 to 1, where 1 means all fibers are aligned in one direction while smaller values mean fibers are less aligned. It is called normalized vector sum of orientation vectors. Actually, it is the length of the sum of orientation vectors divided by the number of angles. To be noted, alignment calculation is based on absolute angles mentioned in (2). 
## Q5: How long does it take to launch the standalone app?
It largely depends on the system configuration. It usually takes a little longer, e.g. a couple of minutes, if the app is run for the first time in a computer.  
## Q6: Mac users: How to allow the system to launch a Mac app from an unidentified developer?
Open Terminal and enter the following code to get your Anywhere option:
sudo spctl --master-disable

To get rid of the Anywhere option, you'll need to go to Terminal again, and this time type:
sudo spctl --master-enable

Refer to the following links for more details: 

https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac 

https://www.macworld.co.uk/how-to/mac-software/mac-app-unidentified-developer-3669596/
## Q7 Mac users: how to launch the app?
Right click the APP(ctrl -click)----->Show Package Contents ----> Contents---->MacOS---->applauncher (right-click and choose open).


