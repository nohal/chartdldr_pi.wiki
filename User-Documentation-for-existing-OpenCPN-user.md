User Documentation for existing OpenCPN users

The chart downloader plugin is a handy tool that can automatically keep your free charts up to date usually with just one or two clicks of the mouse. No longer do you have to go to a web site, download large .zip files then manually unzip them. The plugin will do all that work for you. A bonus feature is that it only downloads charts that have changed since the last time you udpated chart files which can reduce the amount of data downloaded. This tool is just a way to automatically download charts. It does not change the way OpenCPN works and you don't have to use the plugin. You can manually download charts the same as before.

Existing OpenCPN users will no doubt already have charts and they may wish to have the downloader plugin keep these existing charts up to date. Below we explain how the downloader works so that you can utilize it to automatically update your existing charts making it easier and faster to get new charts and to keep them up to date with their online source.

Below is the plugin preferences dialog. Get to it by **Options > Plugins > Chartdldr > Preferences** after you enable the Chartdldr plugin.

![Preferences]
(http://tgp-architects.com/chartdldr/02-Preferences.png)

The Default Path to Charts tells the downloader the top level folder where all your new charts are stored. This default path will be used along with any additional folders defined for each chart catalog to define the entire path to new charts. This may seem a little confusing at first so it may be easier to understand with an example.

Let's assume you have entered the Default Path to Charts as C:\users\All Users\opencpn\Charts. If you want to get the chart catalog for NOAA raster charts for region 4 then all charts for this group will be automatically placed in a folder called C:\users\All Users\opencpn\Charts\RNC\US_REGION04. After downloading there will be many subfolders in this folder corresponding to each chart for region 4.


### 1. Settings for "Predefined" Tab Directory Structure

The **"Predefined" Tab** in **Options > Chart Downloader > Add Catalog**

![Add New Chart Catalog Source]
(http://tgp-architects.com/chartdldr/04-AddNewChartSource-Predefined.png)

uses the **"Default Path to Charts"** which is under 
**Options > Plugins > Chartdldr > Preferences**.


Many users will have their existing charts stored in a folder called BSB_ROOT for raster and ENC_ROOT for vector charts. In the above example there will be no BSB_ROOT folder. So you may be wondering why not. The large .zip files from NOAA have BSB_ROOT or ENC_ROOT as their top level so that it is easier to combine multiple .zip files into a single directory structure. If you unzip each file into a folder then all the chart files will be in one big folder called BSB_ROOT or ENC_ROOT. But OpenCPN does not need all chart files in a single top level directory although you can do this if you like. Also, the downloader does not use these large zip files because there is no point in downloading these big files when only a few charts are updated.

###2. Existing Users have Two Options
There are several options for existing users, however the first task is to understand the Automated "Predefined" Directory Structure provided by the ChartDownloader Plugin. Generally, for Windows Users, selection of the **Options > Charts > Chart Downloader Tab > Add Catalog > "Predefined" Tab** option will cause the charts to always be placed in the pathway defined under preferences which is in the form of: 

`C:/Users/[All Users] or [User Name]/opencpn/Charts`

with RNC (Raster BSB) and ENC (Vector) charts normally being placed in subdirectories below "Charts". 

Existing users can set the **"Default Path to Charts"** under the plugin **Preferences** to:

1. Their existing Chart directory.

2. Accept the suggested directory of this form `C:/Users/[All Users] or [User Name]/opencpn/Charts`

3. Accept the suggested directory given by OpenCPN Manual "Where do I install My Charts?" which for Windows is 'My Documents/Charts' 

### 3. Why locate the main Chart Folder here?

`C:/Users/[All Users] or [User Name]/opencpn/Charts`

This location makes a considerable sense for most users, because all the data associated with Opencpn, Plugins, Routes and Tracks, navobj.xml's, etc are generally located under the next directory up

`C:/Users/[All Users] or [User Name]/opencpn/`

which makes a backup of all Opencpn settings and user and plugin data quite easy. The program itself resides elsewhere.

### 4. What is my current OpenCPN Chart Directory Structure?
The key to this is looking into your Opencpn.ini file which, for Windows Users is usually located here:

`C:/Users/[All Users] or [User Name]/opencpn.ini`

with a good Text Editor such as Note++.
 
Suggestion: The order of the folders below is determined by when the Folder was added. If you would like to rearrange the order (as shown in the Chart File tab), you can manually edit this section, move the pathnames into the order you would like, renumber and save the ini file. If you have more than nine directories listed, when you renumber be sure to change the numbering to  be "01" "02" "03" up to "09" or the order will be shown incorrectly . Changes to the folder order will not change anything in the "Chart Groups". However if you delete a folder the corresponding "Chart Group" may become empty.

A Summary Example follows:

> ```[ChartDirectories]```
> ```ChartDir1=C:\\Data-Dart\\Chart^```
> ```ChartDir2=C:\\Data-Dart\\Chart\\BSB_ROOT^3833189796959```
> ```ChartDir3=C:\\Data-Dart\\Chart\\BSB_ROOT\\02Region^549570326830```
> ```ChartDir4=C:\\Data-Dart\\Chart\\BSB_ROOT\\03Region^523427849392```
> ```ChartDir8=C:\\Data-Dart\\Chart\\BSB_ROOT\\LISoverlap^145949915360```
> ```ChartDir9=C:\\Data-Dart\\Chart\\BSB_ROOT\\Brazil^1130990969414```
> ```ChartDir10=C:\\Data-Dart\\Chart\\ENC-ROOT^8195141991628```
> ```ChartDir11=C:\\Data-Dart\\Chart\\ENC-ROOT\\02Region^1193279887295```
> ```ChartDir12=C:\\Data-Dart\\Chart\\ENC-ROOT\\03Region^1588555144888>```
#

### 5. Existing User Options for effective use of the Chart Downloader
If the existing Chart Directory structure is not using  

`C:/Users/[All Users] or [User Name]/opencpn/Charts`

1. Run two Chart Folder systems, 
  + Your existing files and directory structure
  + The "Predefined" `C:/Users/[All Users] or [User Name]/opencpn/Charts` created when "Adding" a "Catalog" using Chart Downloader just accepting "Predefined".  
  + You will be creating a second main location for currently downloaded charts and your existing charts will remain intact.

2. Leave your charts where they are located and learn how to create "Custom" Chart Catalogs with a user defined path.
 + You will not have to delete and recreate the Chart File directories.
 + You will not have to delete and recreate the Chart Groups.
 + You will need to learn and use "Custom" Chart Catalogs.
 + You will use the Chart File tab folders, or the ChartDirectories section of the Opencpn.ini to create the appropriate custom paths to "Add" catalogs.

2. Move or Copy your Chart folders and files to conform with the "Predefined" Chart Catalog file structure.
 + You will need to move your charts into the "Predetermined" file structure under `C:/Users/[All Users] or [User Name]/opencpn/Charts`
 + You will need to delete and recreate the Chart File directories.
 + You will need to adjust all Chart Groups using the new ChartDirectories.
 + You will need to learn and use "Custom" Chart Catalogs.

### 6. Why change now?
1. OpenCPN Version 4.0 has been released.
1. The plugin file structure has become more mature and is generally using 
`C:/Users/[All Users] or [User Name]/opencpn`
1. It is a good time to organize your Chart Directory now before starting to use Chartdownloader in earnest.
1. It will save time in the long run.