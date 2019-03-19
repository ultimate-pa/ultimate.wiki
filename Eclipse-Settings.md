This page collects advanced settings and plugins for Eclipse.
Before you use them, make sure you have successfully configured Ultimate in Eclipse because the setup takes some time.

# Code analysis plugins
The following plugins help you analyze your code automatically.
You can install them via the Eclipse Marketplace (`Help` -> `Eclipse Marketplace...`) or just follow the links below and drag the install icon in your Eclipse window.
1. [SonarLint](https://marketplace.eclipse.org/content/sonarlint)
2. [Checkstyle Plug-in](https://marketplace.eclipse.org/content/checkstyle-plug)
   (Note: There are other plugins with the prefix "Checkstyle".)
3. [FindBugs Eclipse Plugin](https://marketplace.eclipse.org/content/findbugs-eclipse-plugin)

You have to restart Eclipse afterward.
SonarLint synchronizes its rules with our SonarQube server.
Checkstyle and FindBugs use local rules, so reports might not always be accurately mirrored with out servers.
In most cases, the reports should still be valid.

Below are our configuration suggestions.

## SonarLint
Instructions for SonarLint for Eclipse 4.1, March 2019. 

### Server configuration
* Go to `Window` -> `Show View` -> `Other...`, type `SonarLint Bindings`, and select it.
* Find the new _SonarLint Bindings_ view in your workspace and select `Connect to a SonarQube server...` (only displayed when you did not already connect to some server. Alternatively you can right click inside the _SonarLint Bindings_ view and select `New Server connection...`).
* Select _SonarQube_.
* Use the following URL: `https://monteverdi.informatik.uni-freiburg.de/sonar`.
* Select _Username + Password_.
  * Username: `ultimate`
  * Password: `ultimate`
* Keep the connection name `monteverdi.informatik.uni-freiburg.de`.

<!---
Old configuration:
* Add a new connection: (Note: The names have changed with SonarLint v3.1 and the setup currently does not work with v3.2)
  * URL: `https://monteverdi.informatik.uni-freiburg.de/sonar`
  * Username / Token: `<blank>`
  * Password: `<blank>`
  * Organization: `<blank>`
  * Name: `monteverdi`
* Test the connection (it should work if https://monteverdi.informatik.uni-freiburg.de/sonar is reachable).
* If the connection is rejected due to missing username and/or password, use the dummy Sonar login:
-->

### Project binding configuration
* In the Project Explorer view or Package Explorer view, mark the projects you want to work with.
  If you want to work with all projects, mark them as follows.
  * Mark all projects in your Ultimate workspace.
  * Unmark all projects that already have Sonar bindings.
  * Unmark non-Java projects like Servers, `BA_*`, `Web*`.
  * Unmark all test projects (end in `Test`).
* Right-click on the marked projects and select `SonarLint` -> `Bind to SonarQube or SonarCloud...`.
  * Keep the pre-selected server `monteverdi.informatik.uni-freiburg.de` and click `Next >`
  * Enter `de.uni_freiburg.informatik.ultimate:mavenparent` and click `Finish`.

<!-- INSTRUCTIONS FOR OLD PLUG-IN:
  * The following dialog presents you with the local name of your projects in the left-hand column, and the remote name in the right-hand column.
  * First, click _Refresh project list_ in the dialog.
  * Check for each project that the right-hand column contains the correct identifier. 
  * You can click in a cell of the right-hand column and type an identifier, which will search the projects available on the server.
  * You can also click _Auto bind selected projects_ which will work for most projects.
  * After you are finished, click _Finish_.

_2018-05-22: There might be problems see [#347](https://github.com/ultimate-pa/ultimate/issues/347) for a workaround._
-->

### Other settings
You may want to deactivate sending anonymous data: `Window` -> `Preferences` -> `SonarLint` -> `Miscellaneous` -> _Share anonymous SonarLint statistics_

### Deactivating automatic analysis
If you want to deactivate the automatic analysis of all files, you have to right-click a project in the Package/Project Explorer, go to `SonarLint`, and uncheck _Run SonarLint automatically_.
This creates a folder `.settings` in the respective project folder.
Instead of manually setting this option for all projects that you want to exclude, you can copy this folder to the respective project folders.
Linux users may want to use [this script](https://github.com/ultimate-pa/ultimate/blob/dev/releaseScripts/coding-conventions/ignoreSonarLint.sh) which creates the folder in _all_ projects.

If you deactivate automatic analysis, you may want to set a shortcut key for manual analysis of the currently opened source file.
See the [description below](#eclipse-settings) for how to set shortcut keys - the name of the setting is _Analyze_.

### Usage
* SonarLint automatically analyzes your files (during build, when you save, etc.) unless you deactivated it.
  To manually run an analysis, right-click a project, package, or source file in the Package/Project Explorer and select `SonarLint` -> _Analyze_ (or use the shortcut key if you have configured it).
* The analysis results are shown in a separate view called _SonarLint Report_.
  The view should open whenever an analysis terminates, but you can also find it under `Window` -> `Show View` -> _Other..._ after typing _SonarLint Report_.
* You can right-click a line in the _SonarLint Report_ view and select _Rule description_.
  This opens another view with more explanations.

### Ignoring a SonarLint rule
In certain cases, it may be necessary to tell SonarLint that it should ignore a rule because it is justified in this particular case.
You can use the annotation `@SuppressWarnings("<ruleid>")` or `@SuppressWarnings({"<ruleid1>", "<ruleid2>",...})` for this purpose.
The suppressed warning will still show up as violation of rule _S1309_, but this rule has just information level and serves as reminder for all the places were warnings were ignored.

Eclipse will per default also issue a warning about an unknown warning type.
To configure Eclipse to ignore those unknown warning types, go to `Window` -> `Preferences` -> `Java` -> `Compiler` -> `Errors/Warnings` -> `Annotations` and change `Unhandled token in '@SuppressWarnings'` from _Warning_ to _Ignore_.

## Checkstyle
### Configuration
Go to `Window` -> `Preferences` -> `Checkstyle`
* _New_ -> _External Configuration File_ -> Enter some name (e.g., _Ultimate_) and the location of [this configuration file](https://github.com/ultimate-pa/ultimate/blob/dev/releaseScripts/coding-conventions/checkstyle.xml).
* Set the new configuration as default (_Set as Default_).
* Eclipse asks you to do a full rebuild afterward.

### Usage
* You have to start the analysis manually.
  Right-click a project, package, source file, or the currently opened source file and select `Checkstyle` -> _Check Code with Checkstyle_.
* To see the results, go to `Window` -> `Show View` -> _Other..._, type _Checkstyle violations_, and select it.
* You can double-click or right-click a violation type to see all occurrences.
* To clear the logs, right-click the respective files and select `Checkstyle` -> _Clear Checkstyle violations_.

## FindBugs
### Configuration
Go to `Window` -> `Preferences` -> `Java` -> `FindBugs`
* _Reporter Configuration_:
  Activate `Malicious code vulnerability` and `Security`
* _Plugins and misc. Settings_:
  Deactivate `FindBugs Communal ...` and `FindBugs Cloud ...`
* _Detector configuration_:
  Activate all detectors except _CheckExpectedWarnings_, _EmptyZipFileEntry_, and _PublicSemaphores_

### Usage
* You have to start the analysis manually.
  Right-click a project, package, source file, or the currently opened source file and select `Find Bugs` -> _Find Bugs_.
* To see the results, go to `Window` -> `Show View` -> _Other..._, type _Bug report_, and select it.
* You can right-click a bug report and select _Show Bug Info_ for more information.
* To clear the logs, right-click the respective files and select `Find Bugs` -> _Clear Bug Markers_.



# Eclipse settings

<!-- Keep this one the first item as it is referenced on the installation page -->
* Eclipse creates its own .gitignore files per project by default.
  Since we use a global .gitignore file for Ultimate in the root directory of the repository, those generated .gitignore files might interfere with our global ignores if they are accidentally pushed.
  Go to `Window` -> `Preferences` -> `Team` -> `Git` -> `Projects` and uncheck _Automatically ignore derived resources by adding them to .gitignore_.

* You may want to deactivate automatic building.
  This option is found under `Project` -> _Build Automatically_.

* Use the _Package Explorer_ instead of the _Project Explorer_.
  It allows you to select all projects at once and refresh (Ctrl+A, F5) even if you have closed projects in the selection.
  You find it under `Window` -> `Show View`.

* If you want to set the default user name that is predefined, e.g., when you create a new class documentation, edit your `eclipse.ini` file in the installation folder of Eclipse.
  Adapt the following line and insert it after -vmargs:
  
  `-Duser.name=John Doe (john.doe@email.net)`
  
  You can also set the amount of memory dedicated to Eclipse in this file.
  The changes only apply after you restart Eclipse.

* You may want to change or set shortcut keys.
  Go to `Window` -> `Preferences` -> `General` -> `Keys`, choose the respective action, click the free space next to _Binding_, and enter the key combination.
  Existing assignments have to be deleted first (Backspace).

* To activate Java source view (for built-in classes) you need to download the sources (e.g., under Linux there are usually packages called `java-1.8.0-openjdk-src` or similar).
  Then go to `Window` -> `Preferences` -> `Java` -> `Installed JREs`, double-click your Java version, select _rt.jar_, click _Attach Sources_, and choose the path to the source file _src.zip_.
  Under Linux this file is usually situated in _/usr/lib/jvm/java-1.8.0-openjdk-***/_.
  Eclipse may automatically find the file.

* Eclipse supports automatic code formatting.
  If you want to use it, we recommend to use [this code formatter template](https://github.com/ultimate-pa/ultimate/blob/dev/releaseScripts/coding-conventions/eclipse-java-formatter.xml) to avoid reformatting all the code in a different style.
  For setting up the formatter, go to `Window` -> `Preferences` -> `Java` -> `Code Style` -> `Formatter`, click _Import_, and choose the file.
  You can then format the currently opened source file through `Source` -> _Format_ or by using the shortcut key Ctrl+Shift+F.

* To speed up the start, you can deactivate plugins in `Window` -> `Preferences` -> `General` -> `Startup & Shutdown`.
  There you can also set the option _Refresh workspace on startup_.

* To shrink package names in the Package Explorer, go to `Window` -> `Preferences` -> `Java` -> `Appearance`, check the option for _Compress all ..._, and enter some pattern, e.g., `2.` for two-letter abbreviations.

* Eclipse supports helpful automatic actions when you save a file.
  Go to `Window` -> `Preferences` -> `Java` -> `Editor` -> `Save Actions` and enable the feature.
  We suggest to use at least _Organize imports_ and _Additional actions_.
  See the following screenshot for the full list that we recommend.
  
  ![picture currently not available](https://github.com/ultimate-pa/ultimate/wiki/img/save-actions.png)

* Set the print margin to 120 symbols.
  Go to `Window` -> `Preferences` -> `General` -> `Editors` -> `Text Editors`, check _Show print margin_, and set the number to _120_.

* If you want to use a dictionary, go to `Window` -> `Preferences` -> `General` -> `Editors` -> `Text Editors` -> `Spelling` and choose the path.

* If you want to change code annotations (e.g., yellow underlining of warnings), go to `Window` -> `Preferences` -> `General` -> `Editors` -> `Text Editors` -> `Annotations` and choose your settings.

* The Java compiler has many warnings that can help you detect bugs early during development.
  To activate those warnings, go to `Window` -> `Preferences` -> `Java` -> `Compiler` -> `Errors/Warnings` and select those that you prefer.
  See the following screenshot for the full list that we recommend.
  
  ![picture currently not available](https://github.com/ultimate-pa/ultimate/wiki/img/compiler-warnings.png)
