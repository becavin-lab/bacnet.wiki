### Download Java and Eclipse ###

First you need to have at least Java 1.8 JDK installed on your desktop. http://www.oracle.com/technetwork/java/javase/downloads/index.html

Eclipse should be downloaded here : http://www.eclipse.org/downloads/.
In the installer select directly *Eclipse for RCP and RAP developers*

### Setting up Eclipse RAP environment ###

We will now create a new workspace and install the Target Platform to be able to develop Eclipse RAP websites.

* Create a new workspace named : **workspaceRAP**
* In the welcome page, select *Overview*, and click on *Rich Ajax Platform (RAP)* tutorial.
 This will bring you through the different steps to install RAP Target Platform

![Capture_d_écran__2_](/uploads/64494190d73a3b74ccea2cc5aa4a676c/Capture_d_écran__2_.png)

* **Install the latest stable RAP Target Platform**
* You need to install Eclipse e4 RAP target platform. Go in *Window > Preferences > Plug-in Development > Target Platform*. You should see your installed RAP target platform.

![Capture_d_écran__3_](/uploads/799a2cf921c182c9f152705efb3982ff/Capture_d_écran__3_.png)

* Click on *Edit > Add > Software site* and add Eclipse e4. 

For RAP 3.5, you can add **Eclipse RAP e4 Runtime 3.5 - http://download.eclipse.org/rt/rap/3.5/e4**

* Validate. You should have now a full Eclipse e4 RAP target platform which should look like that:

![Capture_d_écran__4_](/uploads/947bbf1188523f38c7c1b7f73ec199a1/Capture_d_écran__4_.png)

* Finally, Eclipse community provides many tools to help you develop softwares. Go to *Help > Install New Software...*
* In the Eclipse update site (i.e. Photon - http://download.eclipse.org/releases/photon) go in the category *Web, XML, JavaEE and OSGi Entreprise Development* and select:
              1.  *Rich Ajax Platform (RAP) Tools*
              2.  *WAR Products (Incubation)*
              3.  *Eclipse Web Developer Tools, including HTML, JavaScript, CSS, XHTML, and more.*
* Install these plugins
* **You are all set to develop Eclipse e4 RAP websites**


### Import of BACNET ###

* `Git clone` BACNET on your computer : git@gitlab.pasteur.fr:bacnet/Bacnet-public.git
* Import all projects in your workspace by clicking on *File > Import > Existing Projects into Workspace*
* Choose the git folder in the root directory
* Select *BACNET* plugins for RAP development = all except *eclipse.e4.rcp*

![Capture_d_écran__5_](/uploads/cd132815fb240315b21f5297fd6fa731/Capture_d_écran__5_.png)

* Click on *Finish*
* You should have all BACNET plugins installed. Check that you have no **Errors** in the **Problems** windows.

![Capture_d_écran__6_](/uploads/bfe85bfcb9d8a0beb0b6989a3b348a0a/Capture_d_écran__6_.png)

* You are ready to proceed and start developing your own multi-omics website

[Develop your first multi-omics website](First-Step/Develop your first multi omics website)

You can also do some reading about eclipse RAP and RCP (desktop version) architecture

[Eclipse RAP and RCP architecture](First-Step/Eclipse rap and rcp architecture)