## User Documentation for New OpenCPN user

**Purpose:** Chartdldr Plugin provides easy access to: 
* Charts for new users.
* Free chart sources of RNC (raster) and ENC (s-57 vector) Charts through "Catalogs" formatted as xml files. 
* Store Source Catalogs and list and "Update" individual charts and url locations
* Permit selection of charts individually, based on state or in mass.
* Provide easy download and chart update capability to "predefined" and "custom" destination chart folders. 
* Integrates with the Options > Chart selection as a Chart Downloader Tab.
* Provide a means for users to extend the free chart sources as they are found. 

**Requirements:** To use this plugin you must have OpenCPN running and a good internet connection. Since you may be downloading many megabytes of charts it is best to do this with a good connection, hardwired ethernet is best. Poor or interrupted internet connections will create frustration and more trouble messages and there is very little we can do to help you in this situation.
 
**Download the Plugin:** You will find the plugin available for download here where you will find instructions for your OS. Please follow these instructions carefully. If you already have a previous Chartdldr installed in this one case, we suggest installing over the top without installing the previous version in order to preserve your existing Catalogs [**_Pavel, please change if they should uninstall first]_**,  After downloading and installing the plugin, restart OpenCPN and select Options > Charts > Chart Downloader Tab, which is the plugin. There will be no icon.

![Chart Downloader Tab]
(https://github.com/rgleason/chartdldr_pi/blob/Add-Wiki-Images/images/1-Chart-Downloader-Tab.png)
### 1. Chart Downloader Tab
Overview: This screen has two sections.
The top section is for Chart Catalogs which are retrieved from sources on the internet using the "**Add**" button.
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

### 14 Other Actions needed to enable use of downloaded Charts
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
