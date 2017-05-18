Ultimate has a graphical user interface which can be used by Ultimate developers. For users we recommand the command line interface or the web interface.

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