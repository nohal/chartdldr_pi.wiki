## User Documentation for New OpenCPN user

**Purpose:** Chartdldr Plugin provides easy access to: 
* Charts for new users.
* Free chart sources of RNC (raster) and ENC (s-57 vector) Charts through "Catalogs" formatted as xml files. 
* Store Source Catalogs and list and "Update" individual charts and url locations
* Permit selection of charts individually, based on state or in mass.
* Provide easy download and chart update capability to "predefined" and "custom" destination chart folders. 
* Integrates with the Options > Chart selection as a Chart Downloader Tab.
* Provide a means for users to extend the free chart sources as they are found. 

**Requirements:** To use this plugin you should already have OpenCPN installed and a good internet connection. Since you may be downloading many megabytes of charts a good quality internet connection will help. Poor or interrupted internet connections may cause chart downloads to fail or timeout. The plugin will tell you if any charts do not download correctly. It is easy to retry any failed downloads.

![Options Plugin Dialog]
(http://tgp-architects.com/chartdldr/01-PluginDialog.png)

**Download the Plugin:** You will find the plugin available for download [Plugin Downloads](http://opencpn.org/ocpn/downloadplugins) where you will find instructions for your OS. Close OpenCPN before installing the plugin and follow the installation instructions carefully. If you already have a previous beta version of the Chartdldr plugin it is ok to install without uninstalling the previous version. After downloading and installing the plugin start OpenCPN. As with most plugins you first have to enable the plugin. To do that select Options > Plugins. The Chart Downloader plugin will be disabled the first time you run OpenCPN after installing the plugin. Turn the downloader on by clicking the Enable button. Then click the Preferences button to select the options you wish. This might be a good place to explain some concepts used by the Chart Downloader. 


### A Few Concepts:

![Preferences]
(http://tgp-architects.com/chartdldr/02-Preferences.png)

**Default Path to Charts:** 
The first option controls the location of downloaded charts. The Chart Downloader will "recommend" a chart location in the "Default Path to Charts" option. You can use the recommended path or you can use the Browse button to select any path where your downloaded charts will be stored. OpenCPN does not care where you put your charts but you have to tell it where they are so remember what path you have selected as you will need this information after downloading charts. OpenCPN does not care where you put your charts but you have to tell it where they are. So make note of the default chart directory you select as you will need to know this after downloading charts.

![Add New Chart Catalog Source]
(http://tgp-architects.com/chartdldr/04-AddNewChartSource-Predefined.png)

**Chart Catalogs:**
The Chart Downloader relies on catalogs of charts. A catalog is typically an XML file containing the names of charts along with the most recent chart update date and time. The catalog also gives the internet address of the actual chart data. So before downloading any charts we first have to download one or more chart catalogs. Below is the typical Add Catalog dialog window. We will explain its use below.

Catalogs are provided by the chart source provider (e.g. NOAA in the USA). When a catalog is loaded the Chart Downloader automatically scans the existing charts on your computer looking for updates or new charts listed in the catalog. The options to automatically select "All updated charts" and "All new charts" means that during the automatic scan any new or updated charts will be automatically flagged for downloading. Usually you want to select both of these options. If necessary you can change them later by returning to Options > Plugins > Chart Downloader.

**Downloading Charts:**
Once the plugin is enabled and preferences selected we can download some charts. After that we will explain in detail all the buttons and features. Unlike many plugins the Chart Downloader does not appear on the tool bar. It is located on a tab under the Options > Charts section.

This is what the plugin looks like when first opened by clicking Options > Charts > Chart Downloader:

![Chart Downloader Tab]
(http://tgp-architects.com/chartdldr/03-Chart-Downloader-Tab-First-Time.png)
### 1. Chart Downloader Tab
Overview: This screen has two sections.
The top section is for Chart Catalogs. A Chart Catalog will be provided by each supplier of charts. Some chart sources provide many different catalogs. For example, in the USA NOAA provides chart catalogs for each state, region and Coast Guard district. NOAA also supplies a large catalog of all their charts. There are separate raster (RNC) and vector (ENC) NOAA chart catalogs. Other countries may provide similar chart catalogs. The first step in getting new charts is to select the appropriate Chart Catalog. Please read the next item **Add Catalog** 

![Add New Chart Catalog Source]
(http://tgp-architects.com/chartdldr/04-AddNewChartSource-Predefined.png)
### 2. Add Catalog
Click the "**Add**" button to get the "**New chart source**" dialog. There are "**Predefined**" catalogs from several sources. The catalogs are organized similar to folders in a directory. Open each folder to see subfolders. Open subfolders to see catalogs. Select any catalog you like by clicking the catalog description. After clicking the catalog the "**Chart Directory**" will be automatically filled in. This is the directory on your computer where the catalog and the charts for this catalog will be downloaded. If the recommended directory is acceptable click "**OK**". Otherwise you can use the "**Browse**" button to browse to another directory where you want the catalog and charts to be kept. Make a note of the Chart Directory as you will need this information later. Once you are happy with the Chart Directory click "**OK**".

![Please Update Catalog]
(http://tgp-architects.com/chartdldr/05-PleaseUpdate.png)
Now you will see the Chart Catalog listed in the Catalogs section. Note that it will say (Please update first) under the "**Released**" column. Click the catalog name then click the "**Update**" button. The downloader will retrieve the catalog from the server. After the catalog is saved a list of charts will appear in the lower section. Each chart has a check box. If the box is checked then that chart is scheduled to be downloaded. By default any chart not downloaded already or a chart that is out of data will be checked. Usually this is what you want.

![After Update Chart Catalog]
(http://tgp-architects.com/chartdldr/06-AfterUpdate.png)
### 3. Download Charts
Clock the "**Download selected charts**" button. Each chart will be downloaded separately. A progress box will pop as each chart is downloaded. If any charts do not download correctly a warning will pop up at the end. Charts that have been downloaded successfully will change from a status of "New" to "Up to Date". Sometimes a slow internet connection will cause a chart not to download, a Status of "New". You can just click the "**Download selected charts**" button again and any missed charts will be attempted again. 

![After Download Charts]
(http://tgp-architects.com/chartdldr/07-AfterDownload.png)

**Chart Folder Tab and Chart Group Tab reminder.**
A reminder box will pop up to tell you that you have to notify OpenCPN where to find the charts. We'll do that in the next step.

![After Downloading Charts]
(http://tgp-architects.com/chartdldr/08-AfterDownloading.png)

### 4. Chart Files Tab - Add Directory
After you have downloaded the charts for the catalog then you must tell OpenCPN where to find the charts. To do that make a note of the "**Local path**" to the charts in the "Chart Catalog" section. Then click the "**Chart Files**" tab. Then click the "**Add Directory ...**" button. Browse to the same directory where the charts were downloaded and click "**OK**". OpenCPN will scan all the charts and register them for use. (In a later version of the plugin this step will be done automatically but that requires a change to OpenCPN itself. So for now you have to do this step manually.)

![Chart Files Tab - Add Directory]
(http://tgp-architects.com/chartdldr/09-Chart-File.png)

If this is the only catalog you want then you are ready to return back to OpenCPN and start navigating with your new charts. If you want more charts from a different catalog just click the "**Chart Downloader**" tab and add another catalog and get the charts.

**NOTE: BE SURE TO ADD EACH CHART DIRECTORY TO THE CHART FILES TAB. OTHERWISE OpenCPN WILL NOT SEE THE CHARTS.**

### 5 Other Actions needed to enable use of downloaded Charts
Now you have the charts you'd like to use, all downloaded to some specific locations. 
* **Chart Files:** Advise OpenCPN where to look for chart directories, shortening "Scan Entire Chart Database".
* **Chart Groups:** Configure Chart Groups so that it is easy to activate similar groups of charts (geographically and by type of chart, ENC, RNC, CM98, etc) for use. Properly setup, this will speed up panning, zooming and reading of charts, because Opencpn will not have to wade through unused files that are not in the area, or that you haven't selected to be active.

To complete these two operations, please do the following: 
* Click on **Options > Charts > Chart Files Tab**, and "**Add**" your new directories. 
![14-Chart-File](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/14-Chart-File.png)
* Click on **Options > Charts > Chart Group Tab** and "**Add**" a new Chart Group for each geographic or chart type and then add the appropriate chart directory(s) to the new group.
Then when using the program you can right mouse click, Select Chart Group and then pick which Chart Group to use.
![14-Chart-Group](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/14-Chart-Group.png)

For more information about Chart Directory Tab and Chart Group Tab please see the main OpenCPN Documentation.

===========

Once the "**Add**" button settings for source Catalog and destination directory have been accepted the Catalog will appear in the upper window. Selection of "**Update**" button will prompt the new Catalog to query for a current List of Charts (xml file) which will appear in the lower window.
The bottom section has the "**List of Charts**" for the highlighted "**Chart Catalog**" in the upper window. Specific charts can be selected for "**Download**" by checking the boxes or right mouse click in the bottom window area and selecting an appropriate action.
Let's step through this to see how it works.

![Add New Predefined Chart Source]
(https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/2-Add-New-Predefined-Chart-Source.png)
### 2. Add New Predefined Chart Source
Select "**Add**" button, then select a "Predefined" Catalog from the Catalog dropdown menu.You may scroll to the bottom and observe, but for learning purposes, pick thee first one "US RNC Region 02". Hit **Enter** to select.

![OK Predefined Chart Directory is Set Automatically]
(https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/3-OK-Predefined-Chart-Directory-Set-Automatically.png)
### 3. OK Predefined Chart Directory Set Automatically
Since the "**Predefined**" radio button is selected, the Name and URL and destination chart directory are predetermined. Just continue with "**OK**". Note that a "..Charts/RNC/US_Region 02" directory is created. For Windows users, the predefined Chart directory will be under ProgramData/OpenCpn adjacent to other Opencpn data.

![OK Predefined Chart Directory is Set Automatically](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/4-OK-Predefined-Chart-Dir-Set-Automatically-frame.png)
### 4. OK Predefined Chart Directory Set Automatically
This is a closer view of the menu for better inspection.

![Catalog Entered](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/5-Catalog-Entered.png)
### 5. Catalog Entered
Here the "RNC_Catalog_02_Region.." has been entered into the top window. The catalog "Add" date is shown, and by pulling out the Options window you can see the full destination pathname.  Next you must highlight the Catalog, so that "**Update**" button becomes active.

![Chart List Updated Charts checked](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/6-Chart-List-Updated-Charts-checked.png)
### 6. Chart List Updated and Charts checked
When the "Update" Button to the right of the upper window is selected, the Chart List below will be freshly populated. window. Select the top three charts for "Newport", "Approaches to New York" and "Cape Sable". Hit "**Download Selected Charts**" Now several download windows may pop up as these charts are downloaded.

![Downloading Charts](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/7-Downloading-Charts.png)
### 7. Downloading Charts
Downloading...multiple charts can take quite awhile.

![Downloading Charts](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/8-Downloading-Charts.png)
### 8. Downloading Charts
Downloading can be as simple as that with Chartdldr, however you will find that there is more to learn about downloading and using charts, because you need to setup Directory pointers to your chart folders and to define Chart Groups and add folders to the groups. This is described in the OpenCPN manual more completely.

![Three charts downloaded with show local files](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/9-Three-charts-downloaded-with-show-local-files.png)
### 9. Three charts downloaded with "**Show local files**" Menu
Here the first three charts are shown "_Up to Date_" and the button "**Show Local Files**" has been pressed to cause the Destination Folder to open in a separate window.
**Right Mouse Click** in Chart Window will open a selector window with choices for "**Select all**","S**elect none**", "**Select new**", "**Select update**", "**Invert selection**". The user can use these tools as appropriate.
We have downloaded three "US_RNC_Region_02" (raster) charts by "**Adding**" the Region 02 Catalog to the top window, "**Updating**" it to show the List of Charts below, then selecting some charts and "**Downloading**". Now we are going to do the same thing for US_ENC_Region_02 Charts (Vector charts) again, "**Adding**" a new Catalog, using "**Predefined**" radio button.

![ENC Add New Predefined Chart Source](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/10-ENC-Add-New-Predefined-Chart-Source.png)
### 10. ENC Add New Predefined Chart Source
Hit "**Add"** in the upper window area, select US_ENC_Region_02 from the dropdown Catalog menu. Again the Name, URL and Chart Directory are Predefined. You just need to hit "**OK**". Then highlight "**US_ENC_Region_02**" and hit "**Update**" and the new charts in that catalog appear in the lower window.

![ENC Chart List Updated Charts checked](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/11-ENC-Chart-List-Updated-Charts-checked.png)
### 11. ENC Chart List Updated Charts checked
Now select several charts with your mouse or by using right click. Then select "**Download selected Charts**" and the Chart Downloader will start progressively downloading. If there is a chart which fails, uncheck it, download and then try downloading the problem chart.

![Download Selected Charts](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/12-Download-Selected-Charts.png)
### 12. Download Selected Charts
Downloading .... If there is a chart which fails, uncheck it, restart download and then try downloading the problem chart.

![Add New Custom Catalog](https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/13-Add-New-Custom-Catalog.png)
### 13 Add New Custom Catalog
"**Add**" new "Custom" (radio button) Chart Catalog. Note that the Name, URL and Chart directory are completed manually. The **Browse** window for selection of the destination directory is shown. The rest of the custom operation is very similar to "**Predefined**" operation, however note that the URL and Destination directories have to be selected very carefully.

