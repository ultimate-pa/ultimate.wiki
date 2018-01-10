# Build and Usage
Please be aware that Ultimate and the associated tools are all ongoing research, and thus (a) may contain bugs, and (b) have quite unfriendly user interfaces. If you only want to play around with our various tools, we recommend you visit our [web interface](https://ultimate.informatik.uni-freiburg.de).

If you only want to use a fairly recent Ultimate version, you should first try the [latest release](https://github.com/ultimate-pa/ultimate/releases/latest). 

If you really need to build Ultimate, use the instructions here. 

If you have any questions, do not hesitate and open an issue or write a mail to one of the tool authors.

## Building Ultimate
Ultimate can be build on Windows and Linux with the same build process. MacOS should work, but has currently no build support. If you really need a macOS version, contact [Daniel](https://github.com/danieldietsch). 

Note that for most purposes, you also need binaries of CVC4, Mathsat and Z3 in your path.  

### Build Prerequisites 
 * Java JDK (1.8) - note: Java JRE is not sufficient
 * [Maven (>3.0)](http://maven.apache.org/download.cgi)
 * A bash shell (Windows 10 provides one with WSL/LXSS, but you can also use Cygwin)

### Build
* Checkout Ultimate to ``ultimate/``
* ``cd ultimate/releaseScripts/default``
* ``./makeFresh.sh``

Now you can find *.zip files and folders for the main Ultimate tools (in their Linux and Windows version) in the current folder.

## Usage

### Commandline 
_Instructions coming soon_

### Developer GUI 
Ultimate has a graphical user interface which can be used by Ultimate developers. For users we recommend the command line interface or the web interface.

In Eclipse this developer GUI is called `Debug-E4.product`. Please follow the [[Download and Installation|Installation]] in order to start it.

A run of Ultimate is defined by three "things".
1. The actual input file(s) which can be e.g., 
   * a C file (.c or .i),
   * a Boogie file (.bpl),
   * an automata Script file, or
   * a C file in combination with a [violation witness or correctness witness](https://github.com/sosy-lab/sv-witnesses) file.

   You select the input files by pressing the "Open Source" button.
2. The toolchain. E.g., 
    * Procedure Inlining, Large Block Encoding, Automizer, Witness Printer
    * Automata Script interpreter and a graphical visualization of its output
   After selecting the source button the you get a dialog that asks you to compose your toolchain from existing plugins. We recommand that you do not compose a toolchain by yourself but press the "XML Toolchain" button and take one of the toolchains from the `trunk/examples/toolchains` folder.
3. The preferences.
   In "Settings > Preferences" you can configure each plugin. Alternatively you can load a preference file by pressing the "Load settings" button and select a `.epf` file from the `trunk/examples/settings` folder.