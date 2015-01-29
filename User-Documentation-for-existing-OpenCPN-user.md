User Documentation for existing OpenCPN users

### 1. Predefined" Directory Structure
There are several options for existing users, however the first task is to understand the Automated "Predefined" Directory Structure provided by the ChartDownloader Plugin. Generally, for Windows the charts are always placed in 

`C:\\ProgramData\\opencpn\\Charts`

with RNC (Raster BSB) and ENC (Vector) charts being placed in subdirectories below "Charts". The "Predefined" Chart Catalog generally always uses this path: C:\\ProgramData\\opencpn\\Charts

### 2. Why locate the main Chart Folder at C:\\ProgramData\\opencpn\\Charts?
This location makes a considerable amount of sense for most users, because all the data associated with Opencpn, Plugins, Routes and Tracks, navobj.xml's are generally located under the next directory up

`C:\\ProgramData\\opencpn `

which makes a backup of all Opencpn settings and user and plugin data quite easy. The program itself resides elsewhere.

### 3. What is my current OpenCPN Chart Directory Structure?
The key to this is looking into your Opencpn.ini file

`C:\ProgramData\opencpn\opencpn.ini`

with a good Text Editor such as Note++. A Summary Example follows:
```[ChartDirectories]```
```ChartDir1=C:\\Data-Dart\\Chart^```
```ChartDir2=C:\\Data-Dart\\Chart\\BSB_ROOT^3833189796959```
```ChartDir3=C:\\Data-Dart\\Chart\\BSB_ROOT\\02Region^549570326830```
```ChartDir4=C:\\Data-Dart\\Chart\\BSB_ROOT\\03Region^523427849392```
```ChartDir5=C:\\Data-Dart\\Chart\\BSB_ROOT\\04Region^334625477061```
```ChartDir6=C:\\Data-Dart\\Chart\\BSB_ROOT\\MA^22781777401```
```ChartDir7=C:\\Data-Dart\\Chart\\BSB_ROOT\\RI^5688829641```
```ChartDir8=C:\\Data-Dart\\Chart\\BSB_ROOT\\LISoverlap^145949915360```
```ChartDir9=C:\\Data-Dart\\Chart\\BSB_ROOT\\Brazil^1130990969414```
```ChartDir10=C:\\Data-Dart\\Chart\\ENC-ROOT^8195141991628```
```ChartDir11=C:\\Data-Dart\\Chart\\ENC-ROOT\\02Region^1193279887295```
```ChartDir12=C:\\Data-Dart\\Chart\\ENC-ROOT\\03Region^1588555144888```
```ChartDir13=C:\\Data-Dart\\Chart\\ENC-ROOT\\04Region^1035775725201```
```ChartDir14=C:\\Data-Dart\\Chart\\CM93ed2_2010May31^```


Existing Users have several options if they have created a Chart Directory structure that is different than 
