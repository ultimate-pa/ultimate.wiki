This is the current (improvised) workflow for adding a fresh plugin to Ultimate.

 * Copy an existing plugin that is similar (i.e., has the same plugin type as the new one, like IGenerator, ISource, etc.), an rename the copy.
 * Delete all java classes but the classes named OldPluginName.java, OldPluginNameObserver.java, and in case you want a preference page OldPlugNamePreferenceInitializer.java . Rename those classes to NewPlugInName.. .
 * Be sure to leave plugin.xml, MANIFEST.MF, pom.xml .
 * Rename every occurence of OldPluginName to NewPluginName in the leftover files. (Match the old casing, sometimes it is camel case, sometimes all lower case.)
 * Register the new plugin in in MavenParentUltimate/pom.xml . 
    (If this is not done, the Eclipse build will still work, but Jenkins/Maven will not be able to build Ultimate.)
 * Implement the following methods in NewPlugin.java
    (If this is not done, the new plugin is not "seen" by the Ultimate plugin loader)
    * getPluginName()
    * getPluginID()
    * getPreferences() (if you want a preference page)
 * Make sure the new plugin and all its dependencies are loaded in your Eclipse debug configuration.