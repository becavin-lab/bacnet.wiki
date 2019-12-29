### Download Java and Eclipse ###

First you need to have at least Java 1.8 JDK installed on your desktop. http://www.oracle.com/technetwork/java/javase/downloads/index.html

Eclipse should be downloaded here : http://www.eclipse.org/downloads/.
In the installer select directly *Eclipse for RCP and RAP developers*

### Setting up Eclipse RAP environment ###

We will now create a new workspace and install the Target Platform to be able to develop Eclipse RAP websites.

* Create a new workspace named : **workspaceRAP**
* In the welcome page, select *Overview*, and click on *Rich Ajax Platform (RAP)* tutorial.
 This will bring you through the different steps to install RAP Target Platform
![image1](https://github.com/becavin-lab/bacnet/raw/master/wiki/Install_1.png)

* **Install the latest stable RAP Target Platform**
* You need to install Eclipse e4 RAP target platform. Go in *Window > Preferences > Plug-in Development > Target Platform*. You should see your installed RAP target platform.

![Capture_d_écran__3_](https://github.com/becavin-lab/bacnet/raw/master/wiki/Install_2.png)

* Click on *Edit > Add > Software site* and add Eclipse e4. 

For RAP 3.9, you can add **Eclipse RAP e4 Runtime 3.9 - http://download.eclipse.org/rt/rap/3.9/e4**

* Validate. You should have now a full Eclipse e4 RAP target platform which should look like that:

![Capture_d_écran__4_](https://github.com/becavin-lab/bacnet/raw/master/wiki/Install_3.png)

* Finally, Eclipse community provides many tools to help you develop softwares. Go to *Help > Install New Software...*
* In the Eclipse update site (i.e. Eclipse 2019-06 - [http://download.eclipse.org/releases/2019-06](http://download.eclipse.org/releases/2019-06)`) go in the category *Web, XML, JavaEE and OSGi Entreprise Development* and select:
1.  _Rich Ajax Platform (RAP) Tools_ (In the last version of Eclipse these tools are already included)
2.  _WAR Products (Incubation)_ (Not working properly since RAP 3.4)
3.  _Eclipse Web Developer Tools, including HTML, JavaScript, CSS, XHTML, and more._
(You can also use the search bar)
* Install these plugins
* **You are all set to develop Eclipse e4 RAP websites**


### Import BACNET dependencies

To manage Java dependencies BACNET uses Maven central repository. Eclipse provides many easy-to-use tools to import Java libraries through Maven. [M2Eclipse](https://www.eclipse.org/m2e/) should be already installed on your Eclipse. 

You have to add [eGit plugin](https://www.eclipse.org/egit/)
* Go to *Help > Install New Software...* 
* Install all plugins at *http://download.eclipse.org/egit/updates*


### Import of BACNET ###

* `Git clone` BACNET on your computer : git@github.com:becavin-lab/bacnet.git
* Import all projects in your workspace by clicking on *File > Import > Existing Projects into Workspace*
* Choose the git folder in the root directory
* Select *BACNET* plugins for RAP development = all except *eclipse.e4.rcp*

![Capture_d_écran__5_](https://github.com/becavin-lab/bacnet/raw/master/wiki/Install_4.png)

* Click on *Finish*
* You should have all BACNET plugins installed. Check that you have no **Errors** in the **Problems** windows.

![Capture_d_écran__6_](https://github.com/becavin-lab/bacnet/raw/master/wiki/Install_5.png)

* You are ready to proceed and start developing your own multi-omics website

[Develop your first multi-omics website](https://github.com/becavin-lab/bacnet/wiki/Develop-your-first-multi-omics-website)

You can also do some reading about eclipse RAP and RCP (desktop version) architecture

[Eclipse RAP and RCP architecture](https://github.com/becavin-lab/bacnet/wiki/Eclipse-RAP-and-RCP-architecture)