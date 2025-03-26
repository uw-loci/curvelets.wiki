# Downloads and Installation Instructions for CT-FIRE(CTF)
## [Downloads of CT-FIRE](https://github.com/uw-loci/curvelets/releases)
* CT-FIRE 3.0 standalone package (Windows 64-bit, Mac 64-bit)
* CT-FIRE 2.0 standalone package (Windows 64-bit, Mac 64-bit)
* CT-FIRE 3.0 source code
* CT-FIRE 2.0 source code

## Installation Instructions
### Windows 64-bit Standalone
1.	Install MATLAB Compiler Runtime (MCR) software version R2014b (for CTF2.0) MCR for Windows-64 bit systems.  The MCR package can be freely downloaded from the Mathworks, Inc.: [Windows64 MCR 2014b](https://ssd.mathworks.com/supportfiles/downloads/R2014b/deployment_files/R2014b/installers/win64/MCR_R2014b_win64_installer.exe).  Please refer to the Mathworks Website for more detailed installation instructions and troubleshooting.
2.	Download the Windows Standalone application package to a location of user’s choice, and decompress (unzip) it.
3.	To run CT-FIRE double click on the application to launch CT-FIRE.
### Mac 64-bit Standalone
1.	Install MATLAB Compiler Runtime (MCR) software version R2014b (for CTF2.0) MCR for Mac-64 bit systems.  The MCR can be freely downloaded from the Mathworks, Inc.: [MAC MCR 2014b](https://ssd.mathworks.com/supportfiles/downloads/R2014b/deployment_files/R2014b/installers/maci64/MCR_R2014b_maci64_installer.zip).  Please refer to the Mathworks Website for more detailed installation instructions and troubleshooting.
Please Note: The MCR is compiled with Mac OS X El Capitan, version 10.11.6, and should be compatible with older versions. However, Please see the notices from MathWorks.com for newer macOS versions Here.
2.	Download the Mac Standalone application package to a location of user’s choice, and decompress (unzip) it.
3.	To launch the CT-FIRE APP
 Right click the APP (ctrl -click) —–>Show Package Contents —-> Contents—->MacOS—->applauncher (right-click and choose open)
### Linux Standalone (CurveAlign 6.0 or CT-FIRE 4.0)
1.	Install MATLAB Compiler Runtime (MCR) software version R2023b(MCR23.2) for CA6.0 or CTF4.0) for Linux-64 bit systems. The MCR can be freely downloaded from the Mathworks, Inc.: [Linux MCR 2014b](https://ssd.mathworks.com/supportfiles/downloads/R2023b/Release/10/deployment_files/installer/complete/glnxa64/MATLAB_Runtime_R2023b_Update_10_glnxa64.zip). Please refer to the Mathworks Website for installation instructions and troubleshooting.
2.	Download the Linux standalone package to a location of user’s choice.
3.	Decompress(unzip) the above package to a working directory of user’s choice .
4.	 -to run the shell script, type
       ./run_CurveAlign.sh <mcr_directory>
       A typical mcr_directory is: /usr/local/MATLAB/R2023b/   
       CT-FIRE 4.0 basic functions can be launched from CurveAlign 6.0 main GUI. 
5.	Prior to running the software, the startup script and the application file need to be marked as executable with the +x flag, either under properties menu in a file manager or with and appropriate shell command (chmod +x)
6.	To run CT-FIRE open a terminal and set the working directory to the location of CurveAlign or ctFIRE executable (same as step 2) and run “sh runCTF.sh” to start the standalone application.
Please Note: These installation instructions assume a general working knowledge of Linux type systems.  This version was built and tested with Windows 10 Linux subsystem WSL.
## MATLAB source code Version (for CT-FIRE 3.0)
1.	Download the MATLAB source code package([CT-FIRE 3.0](https://github.com/uw-loci/curvelets/releases/download/5.0/CurveletsSourceCode_CurveAlign5.0_CT-FIRE3.0.zip)) and decompress (unzip) it.
2.	Browse to [CurveLab website](http://curvelet.org/download-secure.php?file=CurveLab-2.1.2.tar.gz) to register for an account to sign a licensing agreement, and download the CurveLab 2.1.2 MATLAB package.
3.      Decompress (unzip) the CurveLab-2.1.2 package to the CT-FIRE source code folder (contains subfolder './CurveLab-2.1.2/fdct_wrapping_matlab/')  
4.	In MATLAB, go to CT-FIRE source code folder (contains folders of CurveLab-2.1.2 and FIRE as well as other third-party code) and enter “ctFIRE” at the command window to run CT-FIRE. 
