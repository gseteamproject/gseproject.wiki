# How to Setup Tools for JADE

## Contents

* Obtaining local copy of gseteamproject repository
* Setting of the Eclipse
* Running JADE and RMA
* Stopping JADE

## Links

<table border="0" cellspacing="0" cellpadding="0"><colgroup><col width="188"/><col width="450"/><col width="638"/></colgroup><tr class="ro1"><td style="text-align:left;"><p class="P25"><span class="T11">Name</span></p></td><td style="text-align:left;"><p class="P25"><span class="T11">Description</span></p></td><td style="text-align:left;"><p class="P25"><span class="T11">Link</span></p></td></tr><tr class="ro2"><td style="text-align:left;"><p class="P25"><span class="T7">GitHub Repository</span></p></td><td style="text-align:left;"><p class="P25"><span class="T7">Repository on GitHub</span></p></td><td style="text-align:left;">https://github.com/gseteamproject/gseproject</td></tr><tr class="ro2"><td style="text-align:left;"><p class="P25"><span class="T7">JADE Official Site</span></p></td><td style="text-align:left;"><p class="P25"><span class="T7">Official site for JADE</span></p></td><td style="text-align:left;">http://jade.tilab.com/</td></tr></table>

## Obtaining a local copy
* Open link https://github.com/gseteamproject/gseproject in browser
* Press “Clone or Download” button
* Copy generated link
![](https://github.com/gseteamproject/gseproject/wiki/img/2/1.png)
* Run Git Gui
* Press Clone Existing Repository
* Insert copied link into source location field
* Enter desired to download folder into target directory field
* Press Clone (you need git account in order to do this)
![](https://github.com/gseteamproject/gseproject/wiki/img/2/2.png)
![](https://github.com/gseteamproject/gseproject/wiki/img/2/3.png)
* After several windows with information about download, this window apears
![](https://github.com/gseteamproject/gseproject/wiki/img/2/4.png)

## Setting the Eclipse
* After you started Eclipse you need to select Workspace
* Enter download folder in field
![](https://github.com/gseteamproject/gseproject/wiki/img/2/5.png)
* At first, the workspace has no projects in it, you need to import them
![](https://github.com/gseteamproject/gseproject/wiki/img/2/6.png)
* Select File->Import
![](https://github.com/gseteamproject/gseproject/wiki/img/2/7.png)
* Select General->Existing Projects into Workspace
![](https://github.com/gseteamproject/gseproject/wiki/img/2/8.png)
* Enter current directory into Select root directory field
* Press Finish
![](https://github.com/gseteamproject/gseproject/wiki/img/2/9.png)
* Now there are projects in workspace
![](https://github.com/gseteamproject/gseproject/wiki/img/2/10.png)
* You can observer what is located in project by expanding project tree
* There are jade.jar and testSuite.jar in lib folder
* JRE System Library shows currently used JRE
![](https://github.com/gseteamproject/gseproject/wiki/img/2/11.png)
* In order to switch JRE, you should call context menu and select Properties
![](https://github.com/gseteamproject/gseproject/wiki/img/2/12.png)
* Select necessary JRE from list
* Or locate it through Installed JREs… dialog
![](https://github.com/gseteamproject/gseproject/wiki/img/2/13.png)

## Running JADE
* Select “smartmason/srs/examples.bookTrading/BookTradingExample.java” in project tree
* Choose Debug As/ Java Application in context menu
![](https://github.com/gseteamproject/gseproject/wiki/img/2/14.png)
* JADE Platform starts, and all agents start to work
* This example includes 2 buyer-agents, 2 seller-agents and RMA (remote access agent – JADE graphical user interface)
* All information about work process is shown in Eclipse console
![](https://github.com/gseteamproject/gseproject/wiki/img/2/15.png)

## Stopping JADE
* Before you stop JADE you need to stop all other agents except AMS, DF and RMA
* After you need to select File/Shut down Agent Platform
* If agent platform not stopped properly you have to restart eclipse or even computer to rerun examples
![](https://github.com/gseteamproject/gseproject/wiki/img/2/16.png)
* After successful stop there is some information about it in console
![](https://github.com/gseteamproject/gseproject/wiki/img/2/17.png)