This page collects advanced settings and plugins for Eclipse.
Before you use them, make sure you have successfully configured Ultimate in Eclipse because the setup takes some time.

# Code analysis plugins
The following plugins help you analyze your code automatically.
You can install them via the Eclipse Marketplace (`Help` -> `Eclipse Marketplace...`)
1. SonarLint
2. Checkstyle Plug-in
   (Note: There are other plugins with the prefix "Checkstyle".)
3. FindBugs Eclipse Plugin

You have to restart Eclipse afterward.
Below are our configuration suggestions.

1. SonarLint: See [this separate page](CodingConvention).
   You may want to deactivate sending anonymous data: `Window` -> `Preferences` -> `SonarLint` -> `Miscellaneous` -> _Share anonymous SonarLint statistics_
2. Checkstyle: Go to `Window` -> `Preferences` -> `Checkstyle`
   * _New_ -> _External Configuration File_ -> Enter some name (e.g., _Ultimate_) and the location of [this configuration file](https://github.com/ultimate-pa/ultimate/blob/dev/releaseScripts/coding-conventions/checkstyle.xml).
   * Set the new configuration as default (_Set as Default_).
   * Eclipse asks you to do a full rebuild afterward.
3. FindBugs: Go to `Window` -> `Preferences` -> `Java` -> `FindBugs`
   * _Reporter Configuration_:
     activate `Malicious code vulnerability` and `Security`
   * _Plugins and misc. Settings_:
     deactivate `FindBugs Communal ...` and `FindBugs Cloud ...`
   * _Detector configuration_:
     Activate all detectors except _CheckExpectedWarnings_, _EmptyZipFileEntry_, and _PublicSemaphores_

How to use the plugins:

1. SonarLint:
   * SonarLint automatically analyzes your files.
     If you want to deactivate this behavior, you have to right-click a project in the Package Explorer (or the Project Explorer), go to `SonarLint`, and uncheck _Run SonarLint automatically_.
     This creates a folder `.settings` in the respective project folder.
     Instead of manually setting this option for other projects you want to exclude from automatic analysis, you can copy this folder to the respective project folders.
   * If you deactivate automatic analysis, you may want to set a shortcut key for manual analysis of the currently opened source file.
     See the [description below](#eclipse-settings) for how to set shortcut keys - the name of the setting is _Analyze_.

2. Checkstyle
    * You have to start the analysis manually.
      Right-click a project, package, source file, or the currently opened source file and select `Checkstyle` -> _Check Code with Checkstyle_.
    * To see the results, go to `Window` -> `Show View` -> _Other..._, type _Checkstyle violations_, and select it.
    * You can right-click a violation type to see all occurrences.
    * To clear the logs, right-click the respective files and select `Checkstyle` -> _Clear Checkstyle violations_.

3. FindBugs:
    * You have to start the analysis manually.
      Right-click a project, package, source file, or the currently opened source file and select `Find Bugs` -> _Find Bugs_.
    * To see the results, go to `Window` -> `Show View` -> _Other..._, type _Bug report_, and select it.
    * You can right-click a bug report and select _Show Bug Info_ for more information.
    * To clear the logs, right-click the respective files and select `Find Bugs` -> _Clear Bug Markers_.


# Eclipse settings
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
  Then go to `Preferences` -> `Java` -> `Installed JREs`, double-click your Java version, select _rt.jar_, click _Attach Sources_, and choose the path to the source file _src.zip_.
  Under Linux this file is usually situated in _/usr/lib/jvm/java-1.8.0-openjdk-***/_.
  Eclipse may automatically find the file.

* Eclipse supports automatic code formatting.
  If you want to use it, we recommend to use [this code formatter template](https://github.com/ultimate-pa/ultimate/blob/dev/releaseScripts/coding-conventions/eclipse-java-formatter.xml) to avoid reformatting all the code in a different style.
  For setting up the formatter, go to `Preferences` -> `Java` -> `Code Style` -> `Formatter`, click _Import_, and choose the file.
  You can then format the currently opened source file through `Source` -> _Format_ or by using the shortcut key Ctrl+Shift+F.

* To speed up the start, you can deactivate plugins in `Preferences` -> `General` -> `Startup & Shutdown`.
  There you can also set the option _Refresh workspace on startup_.

* To shrink package names in the Package Explorer, go to `Preferences` -> `Java` -> `Appearance`, check the option for _Compress all ..._, and enter some pattern, e.g., `2.` for two-letter abbreviations.

* Eclipse supports helpful automatic actions when you save a file.
  Go to `Preferences` -> `Java` -> `Editor` -> `Save Actions` and enable the feature.
  We suggest to use at least _Organize imports_ and _Additional actions_.
  See the following screenshot for the full list that we recommend.
  
  ![picture currently not available](https://github.com/ultimate-pa/ultimate/wiki/img/save-actions.png)

* Set the print margin to 120 symbols.
  Go to `Preferences` -> `General` -> `Editors` -> `Text Editors`, check _Show print margin_, and set the number to _120_.

* If you want to use a dictionary, go to `Preferences` -> `General` -> `Editors` -> `Text Editors` -> `Spelling` and choose the path.

* If you want to change code annotations (e.g., yellow underlining of warnings), go to `Preferences` -> `General` -> `Editors` -> `Text Editors` -> `Annotations` and choose your settings.

* The Java compiler has many warnings that can help you detect bugs early during development.
  To activate those warnings, go to `Preferences` -> `Java` -> `Compiler` -> `Errors/Warnings` and select those that you prefer.
  See the following screenshot for the full list that we recommend.
  
  ![picture currently not available](https://github.com/ultimate-pa/ultimate/wiki/img/compiler-warnings.png)