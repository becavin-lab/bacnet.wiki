If you have followed the first tutorial on [How-to install BACNET](https://github.com/becavin-lab/bacnet/wiki/Install-bacnet) you should already have en **Eclipse e4 RAP target platform** installed and all **BACNET plug-ins** ready to work

For this first step we have created a video: [Video tutorial - build multi-omics](https://youtu.be/KqZZyqxQHmg)

We provide a test website named ListeriomicsSample. Clone the database of the website from here : [ListeriomicsSample](https://github.com/becavin-lab/ListeriomicsSample).

![Capture_d_écran__6_](https://github.com/becavin-lab/bacnet/raw/master/wiki/Install_5.png)

The first step to develop your multi omics website with BACNET is to modify the path to your database indicator file (that can be found in your cloned GIT repositery in bacnet folder). 

In Eclipse, expand packages _bacnet > src > bacnet_ and double click on **Database.java**. Change the pathway to the **BacnetDatabase.ini** file corresponding to your OS (lines 89 to 93). 

![Capture_d_écran__7_](https://github.com/becavin-lab/bacnet/raw/master/wiki/Home_1.png)

Next you need to specify in the _BacnetDatabase.ini_ file the correct pathway to your Database. For this go through your folders in your computer and select BACNET repository, open _BacnetDatabase.ini_ file, make the necessary changes and save it.

Once all the path are set to work with your computer you can launch the BACNET platform. 

Open the **plugin.xml** of **bacnet.e4.rap** and update the classpath.

![Update Classpath](https://github.com/becavin-lab/bacnet/raw/master/wiki/classpath.png)

Then click on _Launch a RAP Application_, select the launch configuration **bacnet.e4.rap**. This launch configuration is defined in _bacnet.e4.rap.setup.launch_, select _"Run as"_ then **"1 bacnet.e4.rap.setup"**.

![Capture_d_écran__8_](https://github.com/becavin-lab/bacnet/raw/master/wiki/Home_2.png)

If Eclipse gives you an error saying they are missing dependencies, click on _"Run Configurations > Bundles"_. Add the _"Required Bundles"_ and _"Run"_.

A navigator page should open. If an error appears on the loading of the page, refresh it (F5).
Depending on the size of your screen, zoom back if needed to be able to see all elements (click on the phylogeny tab and check if you can see all seven buttons).

![Capture_d_écran__9_](https://github.com/becavin-lab/bacnet/raw/master/wiki/Home_3.png)

You can now select which database you want to work with at the top of the page. For this tutorial we will use ListeriomicsSample. Be sure you already clone the database from here : [ListeriomicsSample](https://github.com/becavin-lab/ListeriomicsSample). Update the _BacnetDatabase.ini_ file after that to indicate the right database path.

You can now deploy the website. In Eclipse, expand folder bacnet.e4.rap, right click on bacnet.e4.rap.launch, select "Run as" then "2 bacnet.e4.rap".

![Listeriomics_sample](https://github.com/becavin-lab/bacnet/raw/master/wiki/bacnet.rap.png)

Again, if Eclipse gives you an error saying they are missing dependencies, click on _"Run Configurations > Bundles"_. Add the _"Required Bundles"_ and _"Run"_.

If everything went right you should already be able to access to the different tools of ListeriomicsSample website. If not you can now start creating the database using _"bacnet.e4.rap.setup"_

Start adding data to your database by following the instructions for the [Genomics](https://github.com/becavin-lab/bacnet/wiki/Add-Genomes) panel first.