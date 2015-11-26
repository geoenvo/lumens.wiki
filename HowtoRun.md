Last update: 20151126

* Install Git: Git-2.6.3-64-bit.exe (https://git-scm.com/downloads)
* Install latest LUMENS QGIS: LUMENS_Setup_Full.exe
* Install R: R-3.2.0-win.exe (https://cran.r-project.org/bin/windows/base/old/)
* Make sure C:\Users\<username>\AppData\Local\Temp\LUMENS\LUMENS.log file exists, create empty file if necessary
* Extract win-library.zip to R user library folder (D:\documents\R\win-library\3.2)
* Set LUMENS processing R provider settings in QGIS to use R 3.2.0 (Processing => Options and configuration => Providers => R scripts)
    * Check "Activate"
    * Set R folder to R 3.2.0 install path (C:\Program Files\R\R-3.2.0\) => this is the RPATH folder
    * Set R user library folder (D:\documents\R\win-library\3.2) => this is the RLIBS folder
    * Check "Use 64 bit version" if OS supports
* Start a Git Bash console (from the start menu on Windows)
* Execute command in Git Bash console: git clone https://github.com/geoenvo/lumens.git lumens_pyqt
* cd lumens_pyqt
* Backup LUMENS_INSTALL_DIR\apps\qgis\python\plugins\processing\tests\qgis_interface.py and replace it with lumens_pyqt/libs/qgis_interface.py
* Rename mainwindow.bat.sample to mainwindow.bat
* Edit mainwindow.bat with text editor, adjust RPATH and RLIBS variables according to previous step
* Download basemap from http://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/raster/NE1_HR_LC_SR_W_DR.zip (309MB)
    * Extract NE1_HR_LC_SR_W_DR.tif from NE1_HR_LC_SR_W_DR.zip, rename to basemap.tif and place in lumens_pyqt/data/basemap/ folder
* Optional: download vector map from http://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/cultural/ne_10m_populated_places.zip (1.46MB)
    * Extract shapefile set from ne_10m_populated_places.zip, rename each file to landmarks.fileextension and place in lumens_pyqt/data/vector/ folder
* Start LUMENS PyQT from mainwindow.bat
