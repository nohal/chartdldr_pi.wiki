User Documentation for existing OpenCPN users

The chart downloader plugin is a handy tool that can automatically use the internet to keep your free charts up to date. No longer do you have to go to a web site, download large .zip files then manually unzip them. The plugin will do all that work for you. A bonus feature is that it only downloads charts that have changed since the last time you udpated chart files which can reduce the amount of data downloaded. This tool is just a way to automatically download charts. It does not change the way OpenCPN works and you don't have to use the plugin. You can manually download charts the same as before. You must have an internet connection to use the plugin.

Existing OpenCPN users will no doubt already have charts and they may wish to have the downloader plugin keep these existing charts up to date. Below we explain how the downloader works so that you can utilize it to automatically update your existing charts.

### 1. Settings for "Predefined" Tab Directory Structure

Below is the plugin preferences dialog. Get to it by **Options > Plugins > Chartdldr > Preferences** after you enable the Chartdldr plugin.

![Preferences]
(http://tgp-architects.com/chartdldr/02-Preferences.png)

The Default Path to Charts tells the downloader the top level directory where all your charts are stored. This default path will be used along with any additional subdirectories defined for each chart catalog to define the entire path to charts.

Most existing users will want to select the check box labeled **All updated charts** so that is the default. This tells the downloader that you want to download any charts that are newer than the charts you have. You can also select **All new charts**. This will tell the downloader that we also want to automatically download any new charts that don't already exist. Before selecting that we recommend that you read through this documentation and then decide if you need that option or not. Most existing users don't need to use that option.

This may seem a little confusing at first so let's look at an example. Assume you have entered the Default Path to Charts as C:\Users\Dan\Documents\Charts. Then go to the "Predefined" charts tab by selecting **Options > Charts > Chart Downloader > Add Catalog** then select the "Predefined" tab. There you will find a tree of predefined chart catalogs. One of these is the **USA - NOAA and Inland Charts > RNC > by Region > Region 02 - Block Island, RI to Canadian Border**. If you click it you will see something like this:

![Add New Chart Catalog Source]
(http://tgp-architects.com/chartdldr/04-AddNewChartSource-Predefined.png)

Many users will have all their existing raster charts stored in one directory called BSB_ROOT and vector charts in one directory called ENC_ROOT. In the above example there is no BSB_ROOT directory and you may be wondering why not. The large .zip files from NOAA have BSB_ROOT or ENC_ROOT as their top level so it will be easier to combine multiple .zip files into a single directory structure. If you unzipped multiple files into the same directory then all your chart files will be in one big directory called BSB_ROOT or ENC_ROOT.

If you already have some region 2 charts in a directory called BSB_ROOT and you want to keep them up to date just click on the Browse button or edit the path in **Chart Directory** so that it points to the BSB_ROOT or whatever the directory name where region 2 charts are stored now. Then click OK and you are ready to update your region 2 raster charts.

After clicking OK you will be back at the main plugin screen. Click the button on the right labeled **Update**. This will check your existing charts against the current NOAA region 2 database. Any existing charts that are out of date will be marked with a check box and the status will show **Update available**. Any charts that are not in your chart folder will show status as **New**. The rest will show status **Up to date**. If you want to get some new charts scroll through the list of charts. Click the check box of any new charts you would like to see.

Download all the charts with a check box by clicking the button at the bottom labeled **Download selected charts**.

If the status shows **New** for every chart you will may a message that no charts were selected for download. In that case you may not have gotten the chart directory right. You can edit the chart directory by clicking the button labeled **Edit...**. This brings up a dialog box similar to the Add Catalog button except you can edit the Name, URL and Chart Directory. Be careful if you change the URL because if the wrong URL is given the chart downloader will not be able to find the NOAA chart catalog. Once you have the Chart Directory correct click OK then **Update** followed by **Download selected charts**. All your existing charts for region 2 charts will be updated to the latest revision.

Once you have downloaded charts go back to **Options > Charts > Chart Files**. Click **Scan Charts and Update Database** checkbox then OK. That will inform OpenCPN about the new charts you have downloaded.

###2. Existing Users have Two Options

You can keep all your charts updated in their existing directories (typically two directories called BSB_ROOT and ENC_ROOT) or you can keep each group of charts in separate directories. This latter choice is what the downloader does by default. It puts each new group of charts into a new directory beneath the **Default Path to Charts** in **Preferences**. This makes it easier to define groups of charts in OpenCPN.

If you want to keep your charts in their existing directories then when adding each catalog simply change the **Chart Directory** so it points to the BSB_ROOT or ENC_ROOT or whatever directory your chart files are in now. If your existing charts are in two big directories (ENC_ROOT and BSB_ROOT) you may wish to add just the catalogs ALL RNCs and ALL ENCs. Make sure the **Chart Directory** for each one points to the correct root directory (e.g. BSB_ROOT or ENC_ROOT).

If you decide to add chart catalogs in different directories you must inform OpenCPN about each directory. In the **Options > Charts > Chart Files** add each new chart directory using the **Add Directory...** button. You only have to do this once for each new chart directory you create.

That's pretty much all there is to setting up the downloader for existing charts.  Next we look at how to keep your chart catalogs up to date.

Once you have everything set up the way you like there is a one-button update process available. It is labeled **Update All**. This button will update each catalog starting from the first one and then download any updated charts according to the Preferences check boxes. Usually this will be **All updated charts**. If you want to get all new charts automatically with one-button update then select **All new charts** in Preferences too.

**IMPORTANT!!** Every time you update charts you have to go to the Chart Files tab and select **Scan Charts and Update Database** then click OK. If you forget to do this OpenCPN may show an old version of some charts. At some time in the future this extra step may be eliminated but until then it is very important to let OpenCPN know any time you have updated the chart files.


********************** BELOW HERE NEEDS MORE WORK ************************

###3. Existing Users have Two Options

Whatever chart 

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