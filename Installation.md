# Download and Installation

## Prerequisites 
Install the following software packages
 * [Eclipse for RCP/Plugin Developers](http://www.eclipse.org/downloads)
 * Java JDK (1.7) - note: Java JRE is not sufficient
 * [Maven (>3.0)](http://maven.apache.org/download.cgi)
 * A working copy of Ultimate
 
## Prepare Eclipse 
When you first start Eclipse, create some workspace (not the Ultimate Workspace). **You need to prepare Eclipse first, or else it will mess up your Ultimate Workspace settings.** 

You need additional software installed in Eclipse. Install it with "Help" -> "Install New Software..."
 * From "Luna - http://download.eclipse.org/releases/luna" 
  * C/C++ Development Tools	(version as of time of writing: 8.6.0.xxx)
  * C/C++ Development Tools SDK	(version as of time of writing: 8.6.0.xxx)

You also need additional m2e connectors. Open the m2e Marketplace with "Window" -> "Preferences" -> "Maven" -> "Discovery" -> "Open Catalog"
 * Search and Install "Tycho Configurator"

Now your Installed Software should look like this: 

![](https://github.com/ultimate-pa/ultimate/wiki/img/ultimate-kepler-sw.png)
  
## Create Ultimate Workspace 
The Ultimate sources have to be loaded into Eclipse ("ULTIMATE" is used as a deprecation for the Ultimate trunk directory):
 * Creating a workspace for ULTIMATE
   * Eclipse asks for a '''workspace''' at first start, you '''must give the directory ULTIMATE/source'''. If Eclipse should not ask or if one would add a new environment to an already existing installation, it can be found in "File->Switch Workspace"
   * Chose "File->Import->General->Existing Projects into Workspace"
   * In "select root directory", use the directory ULTIMATE/source. In "Projects", a longer list should be visible, where everything should be checked. Here you can click on "Finish".

Now, the "Package Explorer" should be filled with some existing projects.

## Create Run Configuration 
 * Open the project "BA_SiteRepository" 
 * Open the file `Debug-E4.product` (resp. `Debug-E3.product` if you use Eclipse 3)
 * In tab "Overview", section "Testing": 
  * Click "Synchronize"
  * Click "Launch an Eclipse application"

As a result, Ultimate with Debug View should start and you should have an entry in your Run Configurations and Run Hisory that you can use to run Ultimate from here on. 
  
For different Configurations (e.g. Console or CDT Plugin), ask your advisor. 

## Custom VM Arguments (e.g. more memory) 
 * Open "Run"->"Run Configurations" dialog 
 * Open tab "Arguments"
 * Write in field "VM Arguments": -Xmx4096M -Xms1024M
 * The first argument sets the maximum heap size to 4096M (mega byte) and the second one the initial heap size to 1024M.
 * Never forget the M, otherwise Java uses bytes.
 * for more options see [http://stas-blogspot.blogspot.de/2011/07/most-complete-list-of-xx-options-for.html] or 
  * use java -XX:+PrintFlagsFinal to print available -XX options. 
  * More diagnostic and experimental options can be added to list with following options: 
   * -XX:+UnlockDiagnosticVMOptions 
   * -XX:+UnlockExperimentalVMOptions (for Sun)

## Troubleshooting
 * If you work with Eclipse Mars under Windows and get an error message like 

 "the archive: C:/Program%20Files%20(x86)/Eclipse%20Mars/plugins/org.eclipse.swt.win32.win32.x86_64_3.104.0.v20150528-0211.jar which is referenced by the classpath, does not exist."

   you have encountered a bug in Eclipse Mars. Namely it cannot deal with directory names containing spaces.
   A solution can be found here:
 [http://stackoverflow.com/questions/31140101/eclipse-mars-ant-task-references-missing-swt-library]

### Note
Dont forget to add new developers to the Ultimate mailing list (see [[Add developers|AddDeveloper]]).