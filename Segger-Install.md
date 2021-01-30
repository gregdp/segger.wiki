

To install the latest version:

Mode 1, without script:

1. Download and install <a href="https://www.cgl.ucsf.edu/chimera/download.html">Chimera</a>.
* On Windows, install to your home folder rather than to "Program Files". In the latter, the OS may not allow further modifications at a user level, i.e. adding this plugin.
2. Start Chimera. This typically does a check that it is as downloaded, i.e. not modified yet.
* On MacOS, you may see a warning message on first that it is from an unidentified developer. Click Open Anyway in the dialog; if that option is not there, go to System Settings, Security and Privacy, and you should see the 'Open Anyway' there.
3. Quit Chimera.
4. First, we have to remove any older version of Segger if it is there. Open the folder where Chimera was installed in Finder, Windows Explorer or other File Manager software.
5. On a Mac, in Finder navigate to the folder where Chimera was installed, it is called Chimera. Right click on it, then select 'Show Package Contents'. Navigate to 'Contents', then 'Resources', then 'share' folders. Find the Segger folder, right click on it and choose 'Move to Trash'. (If it's not there, continue as below).
6. On Windows or Linux, simply navigate to Chimera/share and delete the Segger folder there.
6. <a href="https://github.com/gregdp/segger/tree/master/download">Download</a> and unzip latest version of Segger.
7. In Chimera, from the Favorites Menu, select Preferences...
8. Select Category: Tools
9. Click 'Add...' button at the bottom of the dialog.
10. Navigate to the downloaded folder, select the Segger folder. Click 'Open' at the bottom.


Mode 2, by script:

1. <a href="https://www.cgl.ucsf.edu/chimera/download.html">Download</a> and install Chimera. 
* Run it once before installing the plugin; on some platforms, e.g. MacOS, you may see a warning message on first run which you have to accept. This may prevent further issues after adding the plugin.
* On Windows, install to your home folder rather than to "Program Files". In the latter, the OS may not allow further modifications at a user level, i.e. adding this plugin.
2. <a href="https://github.com/gregdp/segger/tree/master/download">Download</a> latest version of Segger.
3. In a terminal, navigate to where the file was downloaded, then run the install script, e.g.:
* cd ~/Downloads
* unzip Segger_2_1.zip
* cd Segger_2_1
* python install.py ~/Desktop/Chimera.app
* (in the above, replace ~/Desktop/Chimera.app with the folder where Chimera was installed)
4. Note that on Windows, python may not be already installed; you may however use the python bundled with Chimera itself, e.g.:
* cd Downloads\Segger_2_4
* "C:\Users\greg\Chimera 1.14\bin\python.exe" install.py "C:\Users\greg\Chimera 1.14"
* (in the above, replace "C:\Users\greg\Chimera 1.14" with the directory where Chimera was installed)

To run:
1. Start Chimera*
2. Start Segger: Tools -> Volume Data -> Segger
3. See [more details and tutorials] (https://github.com/gregdp/segger/tree/master/tutorials)

\* On Mac OS, an error message may be shown on first run after installing, see [here](https://www.santoshsrinivas.com/disable-gatekeeper-in-macos-sierra/) for solution.


