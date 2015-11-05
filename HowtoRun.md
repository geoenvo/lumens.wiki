* Install latest LUMENS QGIS: LUMENS_Setup_Full.exe
* Install R: R-3.2.0-win.exe
* Make sure C:\users\Public\LUMENS\LUMENS.log file exists, create empty file if necessary
* Extract win-library.zip to R user library folder (D:\documents\R\win-library\3.2)
* Set LUMENS processing R provider settings in QGIS to use R 3.2.0 (Processing => Options and configuration => Providers => R scripts)
    * Check "Activate"
    * Set R folder to R 3.2.0 install path (C:\Program Files\R\R-3.2.0\)
    * Set R user library folder (D:\documents\R\win-library\3.2)
    * Check "Use 64 bit version" if OS supports
* Do: git clone https://github.com/geoenvo/lumens.git lumens_pyqt
* Rename mainwindow.bat.sample to mainwindow.bat
* Set RPATH and RLIBS variables in mainwindow.bat according to previous step
* Optional: download basemap from http://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/raster/NE1_HR_LC_SR_W_DR.zip (309MB)
    * Extract NE1_HR_LC_SR_W_DR.tif from NE1_HR_LC_SR_W_DR.zip, rename to basemap.tif and place in lumens_pyqt/data/basemap/ directory
* Optional: download vector map from http://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/cultural/ne_10m_populated_places.zip (1.46MB)
    * Extract shapefile set from ne_10m_populated_places.zip, rename each file to landmarks.fileextension and place in lumens_pyqt/data/vector/ directory
* Start LUMENS PyQT from mainwindow.bat