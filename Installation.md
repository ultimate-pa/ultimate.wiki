# Download and Installation
This page explains how you setup a development environment for Ultimate. If you only want to produce a binary and use some of the tools, please have a look at [[Build and Usage|Usage]].

## Prerequisites 
Install the following software packages
 * [Eclipse for RCP/Plugin Developers](https://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/neonr) 
 * Java JDK (1.8) - note: Java JRE is not sufficient
 * [Maven (>3.0)](http://maven.apache.org/download.cgi)
 * A working copy of Ultimate

## Prepare Eclipse 
When you first start Eclipse, create some workspace (not the Ultimate Workspace). **You need to prepare Eclipse first, or else it will mess up your Ultimate Workspace settings.** 

You need additional software installed in Eclipse. Install it with "Help" -> "Install New Software..."
  * From "Neon - http://download.eclipse.org/releases/neon"
    * C/C++ Development Tools	(version as of time of writing: 8.8.0.xxx)
    * C/C++ Development Tools SDK	(version as of time of writing: 8.8.0.xxx)
    * m2e - Maven Integration for Eclipse (includes Incubating components) (version as of time of writing: 1.6.2.xxx) (automatically included for some versions of Eclipse)
  * Optional components for developing Ultimate's web frontend
    * JST Server Adapters
    * JST Server Adapters Extension
    * Eclipse Java EE Developer Tools
    * WAR Products (Incubation)
    * Equinox Target Components
    * Eclipse Java Web Developer Tools
    * Eclipse Web Developer Tools


You also need additional m2e connectors. Open the m2e Marketplace with "Window" -> "Preferences" -> "Maven" -> "Discovery" -> "Open Catalog"
 * Search and Install "Tycho Configurator"

Now your `Installed Software` should look like this (it may be missing the Oomph Setup plugin, depending on which installer you used): 

![](https://github.com/ultimate-pa/ultimate/wiki/img/ultimate-mars-sw.png)

## Create Ultimate Workspace 
The various Ultimate plugins have to be loaded into Eclipse ("ULTIMATE" is used as abbreviation for the Ultimate trunk directory). First, you have to create a workspace:
  * Eclipse asks you to choose a _workspace_ at startup. Use the directory "ULTIMATE/source". If the "Workspace Launcher" dialog is not shown, it can be found by selecting "File -> Switch Workspace".

Set preferences in your new workspace: 
  * [Prevent creation of `.gitignore` files](#git-and-eclipse)
  * Set Ant properties:
    * Open the dialog "Window -> Preferences -> Ant -> Runtime"
    * Go to the tab "Properties" and add the following properties if they are not already there (<name>:=<value>):
      * `workspacedir`:=`${workspace_loc}`

Import all Ultimate plugins: 
  * Choose "File -> Import -> General -> Existing Projects into Workspace".
  * In "Select root directory", use the directory "ULTIMATE/source". In "Projects", a list of available projects should appear.
  * Select everything except "Website" and "WebsiteEclipseBridge".
  * Click "Finish".

Now, the "Package Explorer" should be filled with some existing projects.

If you cannot build Ultimate because most of the projects have errors, check the [[Troubleshooting]] section of the Wiki. 

## Create Run Configuration 
 * Open the project "BA_SiteRepository" 
 * Open the file `Debug-E4.product`
 * In tab "Overview", section "Testing": 
  * Click "Synchronize"
  * Click "Launch an Eclipse application"

As a result, Ultimate with Debug View should start and you should have an entry in your Run Configurations and Run History that you can use to run Ultimate from here on. 
  
Different configurations (e.g. Console or CDT Plugin) can be run in the same way, just select another `.product` file.

## Custom VM Arguments (e.g. more memory) 
 * Open "Run"->"Run Configurations" dialog 
 * Open tab "Arguments"
 * Write in field "VM Arguments": -Xmx4096M -Xms1024M
   * The first argument sets the maximum heap size to 4096M (mega byte) and the second one the initial heap size to 1024M.
   * Never forget the M, otherwise Java uses bytes.
 * `-agentlib:hprof=depth=7,cpu=samples` can be used for profiling.
 * for more options see [[http://stas-blogspot.blogspot.de/2011/07/most-complete-list-of-xx-options-for.html]] or 
   * use java -XX:+PrintFlagsFinal to print available -XX options. 
   * More diagnostic and experimental options can be added to list with following options: 
     * -XX:+UnlockDiagnosticVMOptions 
     * -XX:+UnlockExperimentalVMOptions (for Sun)

## Git and Eclipse
Eclipse creates its own .gitignore files per project by default. Since we use a global .gitignore file for Ultimate in the root directory of the repository, those generated .gitignore files might interfere with our global ignores, if they are accidentally pushed.

To prevent Eclipse from generating own .gitignore files for each project, we recommend to disable the corresponding option:
 * Go to Window -> Preferences -> Team -> Git -> Projects and disable the "Automatically ignore derived resources by adding them to .gitignore" setting (see screenshot below).

![](https://github.com/ultimate-pa/ultimate/wiki/img/gitignores.png)

### Note
Whoever introduces new developers: do not forget to add her/him to the Ultimate mailing list (see [[Add developers|AddDeveloper]]).