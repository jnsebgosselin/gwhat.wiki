# User Manual
## Installation
WHAT can run on Windows, Linux, or OS X computer operating systems. However, an executable version of the program is currently only produced for Windows. For the Linux and OS X platforms, the software can be run directly from the source code, provided that Python 2.7 and all the required third party packages are installed on the computer (Pyside, NumPy, matplotlib, xlrd).

The program is distributed in a Zip archive that can be unzipped to any location by the user. This archive file contains:

1. a stand-alone executable of the program compatible with Windows 7 or XP (WHAT v4.0.7.exe);

2. the GNU General Public License (LICENSE);

3. a folder named “WHAT” which contains all the necessary files for the program to run.

4. a folder named “Project” where all input and output files used or created by WHAT are stored by default. In this folder are included samples of input and output files that provide a quick and convenient way to test and learn the various features of the program.

Once the content of the Zip archive has been extracted, the program can be started directly from the executable file. It can be noticed that the size of the Zip archive is rather large (~100 MB). This is due to the fact that in order to produce a stand-alone version of the program WHAT, an important portion of Python along with third party libraries, such as NumPy and Pyside, must also be included in the package. This allows to run the software conveniently from anywhere on the computer, or even from a USB stick, without any installation of the program. More importantly, this prevents compatibility issues with ArcGIS add-ons that also require Python.