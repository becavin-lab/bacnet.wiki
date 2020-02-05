## Finalize your multi-omics website

Providing all datasets have been integrated into the database using _**bacnet.e4.rap.setup**_, the multi-omics website is ready to publish. Prior to deployment the user can create the initial view of the website and select the visualization tools to add. 

First you can modify the setup view from **bacnet.e4.rap.InitViewListeriaSample**, or create your own. this view should be registered in the **bacnet.e4.rap.Application.e4xmi** file. This file is the model application of your multiomics website. It is an xml-like file which declare all components of your application, as defined in Eclipe RCP e4 API. Add your view in the _**Part descriptor**_ section and also in the _**Part Stack**_ section.

![application.e4xmi..PNG](https://github.com/becavin-lab/bacnet/blob/tutorial/wiki/application.e4xmi..PNG)

Finally declare in the _**database.ini**_ file at the source of every _/Database/_ folder. It gives the correct ID of the view you want to initialize at the start of your website. This _database.ini_ file is the first file started when running the website. You can add specific variables to use through your whole website through this file.

![database.ini](https://github.com/becavin-lab/bacnet/blob/tutorial/wiki/database.PNG)

## Create the war product

Once all your website is setup, and everything is working when running _eclipse.rap_, you can export it in **.war** file. Eclipse IDE provide an export tool to create .war file from _bacnet.e4.rap_ package. 
* Select _bacnet.e4.rap_
* Click  _File > Export_
* Select _Plugin-in Development > WAR Product_
* Click _Next_ and follow the different step until you can click to _Finish_

**The export tool might encounters problems but as soon as your .war file has been created you are good to go**. The WAR product tool not being maintained anymore it encounters problem with recent version of Eclipse.

## Deploy on Apache Tomcat

You can then deploy on Apache Tomcat server the .war file. Install first [Apache Tomcat server](https://tomcat.apache.org/) on your desktop or distant server. Then use the Manager App portal and add your .war file in the _**WAR file to deploy**_ section

![Tomcat App manager](https://github.com/becavin-lab/bacnet/blob/tutorial/wiki/tomcat.png)

By default the app will search an init file _**BacnetDatabases.ini**_ in _"/srv/data/BacnetDatabases.ini"_. You can change this path by changing **bacnet.Database.PATH_WEBSITE** value. (Export again in .war to take change into account).

**BacnetDatabases.ini** should be present in your server. Copy and modify the one present in Bacnet project folder [Bacnetdatabase.ini](https://github.com/becavin-lab/bacnet/blob/master/BacnetDatabases.ini). Modify the path of your project, to add the path of your multiomics website on desktop or distant server.

If everything is setup correctly your website should run but no dataset should display as nothing have been put on the server.

## Deploy your database

The database made of flat files should be uploaded onto the server, no SQL like architecture is needed. This makes the personalized website easy to deploy and update on every server type. 
* Find your database folder on your desktop. (For example _/home/data/ListeriomicsSample/_)
* Compress the folder
* Copy the file on your server
* Extract the files
* Update **BacnetDatabase.ini** file to indicate the new location of you database (For example /srv/data/ListeriomicsSample_)

Your website should run correctly and you should be able o visualize your datasets on the _genome viewer_ or _expression Atlas_.
**Good Job! Your first multi-omics website is running.**
It should look like this: [ListeriomicsSample](http://www.genomique.info:10080/ListeriomicsSample/)

## Create a Java software version

If needed the website can also be exported in .jar file or with an executable file to be installed locally for private communication within one laboratory. For that you should switch to _**bacnet.e4.rcp target platform**_. The database which will be used is the same but the interface will not be _bacet.e4.rap_ anymore. import and use _bacnet.e4.rcp_ instead. All views can be used in this version, providing they are included in **bancet.e4.rcp.Application.e4xmi**.

To visualize the results select **bacnet.e4.rcp/META-INF/MANIFEST.MF**, in the _Overview_ section. click on **Launch an Eclipse application**. A multi-omics desktop application should run !
(If Eclipse gives you an error saying they are missing dependencies, click on "Run Configurations > Bundles". Add the "Required Bundles" and "Run".)

Then you can use the **Export Wizard** from the _MANIFEST.MF_ file to create .jar file or executable which should be installed afterwards on local desktop.