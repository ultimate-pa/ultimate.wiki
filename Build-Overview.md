## Ultimate Build System 

### How-Tos 
**RCP Feature hinzufügen und für Build mit Maven/Tycho konfigurieren**  
 1. Dialog öffnen: "File ->  New -> Other -> Plug-in Development -> Feature Project"
 2. Als Namen "BA_Feature<eigentlicherName>" eingeben, danach "Next >" wählen. 
 3. Gewünschte Plugins wählen (nur Plugins, die bei uns als Projekte eingebunden sind. Abhängigkeiten sollten automatisch durch das Buildsystem aufgelöst werden).
 4. Feature-Projekt in ein Maven-Projekt konvertieren
  1. Kontextmenü für Feature-Projekt "-> Configure -> Convert to Maven Project"
  2. Die Version muss der Version des Plugins entsprechen (siehe MANIFEST.MF). Standard ist "0.0.1".
  3. Packaging: "eclipse-feature"
  4. Wechseln in Tab "pom.xml"
  5. XML-Code zwischen `<project>...</project>` einfügen:  
  ```xml
    <parent>
    	<artifactId>UltimateTychoParent</artifactId>
    	<groupId>Ultimate</groupId>
    	<version>0.0.1-SNAPSHOT</version>
    	<relativePath>../UltimateTychoParent/pom.xml</relativePath>
    </parent>
  ```
 5. (Optional): Plattformen konfigurieren
  1. XML-Code zwischen `<project>...</project>` einfügen:  
  ```xml
	 <build>
		<plugins>
		  <plugin>
			<groupId>org.eclipse.tycho</groupId>
			<artifactId>target-platform-configuration</artifactId>
			<version>${tycho-version}</version>
			<configuration>
			  <resolver>p2</resolver>
			  <environments>
				<environment>
				  <os>win32</os>
				  <ws>win32</ws>
				  <arch>x86</arch>
				</environment>
				<environment>
				  <os>win32</os>
				  <ws>win32</ws>
				  <arch>x86_64</arch>
				</environment>
			  </environments>
			</configuration>
		  </plugin>
		</plugins>
	  </build>
  ```
  2. Jeder <environment></environment> Block beschreibt eine Plattform. Ich finde gerade keine gute Übersicht über die möglichen Keywords. Wenn das jemand findet, bitte hier eintragen. 
 6. Sicherstellen, das alle Plugins des Features für Build durch Maven konfiguriert sind. Falls neue Module hinzugefügt wurden, sollten diese bereits einmal mit Maven gebaut worden sein, damit Dependencies aufgelöst werden können. Im Zweifel DD fragen.
 6. Das neue Feature in die Hierarchie einfügen, aktuell z.B. in BA_MavenParentUltimate. Dazu in der pom.xml des Parents zwischen <modules></modules> einen neuen Eintrag "<module>../BA_Feature<eigentlicherName></module>" einfügen. 

**Build Binary**

1. Goto ``trunk/source/BA_MavenParentUltimate`` folder.
2. Execute ``mvn clean install -Pmaterialize``.
3. Find binary in ``/trunk/source/BA_SiteRepository/target/products``.