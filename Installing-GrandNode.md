This article desribes how to download GrandNode, upload, configure and install it on your server. First of all you need to check that your hosting have minimal system requirments. Next step is to download as we recommend the newest version of GrandNode. You can choose version with source code or not, it depends on your preferences.

**Running the site using IIS (version without source code)**

It is simple. To use IIS, copy all files from GrandNode package to an your IIS virtual directory (or site root), and then open browser and view your site. If you are using IIS 7, configure it to run in integrated mode, and configure the application pool to run the .NET Framework version 4.

**Urgent:** If you want to run completly clean installation of GrandNode, you have to delete Settings.txt and InstalledPlugins.txt from your AppData directory in GrandNode package. Helpful might be this article.

**Running the site using Visual Studio (version with source code)**

Extract your GrandNode source code version to local computer. Then open this file and run Nop.Web project:

![Extracted GrandNode](http://docs.grandnode.com/download/attachments/884797/ed6gld.jpg?version=1&modificationDate=1453109234698&api=v2)

**Urgent:** Visual Studio Express users will see the following message when opening the Visual Studio solution (.sln) file: "Solution Folders are not supported in this version of Visual Studio. Solution Folder 'Solution Items' will be displayed as unavailable", but you can still build and run the projects.


**Installation process**

To ensure a successful installation of Grand node must have write permissions to these files and directories
*     \App_Data\
*     \bin\
*     \Content\
*     \Content\Images\
*     \Content\Images\Thumbs\
*     \Content\Images\Uploaded\
*     \Content\files\ExportImport\
*     \Plugins\
*     \Plugins\bin\
*     \Global.asax
*     \web.config

Before running installation be sure that you have MongoDB running as service or you have MongoDB database hosting (for example MongoLAB.com). At first opening site you will be redirected to

 ![Installation](http://docs.grandnode.com/download/attachments/884797/image2017-3-28%208%3A38%3A18.png?version=1&modificationDate=1490683194712&api=v2)

After filling the visible form you will be transferred to the main page of your shop.

Other ways of installation:
[How to install GrandNode with Docker](https://grandnode.com/weekly-tips-4-build-and-run-the-grandnode-with-docker-for-linux-containers)
[How to install GrandNode with Docker for Linux containers](https://grandnode.com/how-to-install-grandnode-core-400-on-linux)
