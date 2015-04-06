## Compiling iAnt Code

Once ARGoS is installed on your system. You can download the files in this repository, compile them for your system, and run the iAnt CPFA in ARGoS.

1. [Download](https://github.com/BCLab-UNM/iAnt-ARGoS/archive/master.zip) the iAnt-ARGoS files or clone this repository and unzip the folder in a directory of your choice.
    * The file and folder structure of this repository is designed to make use of the cmake build tool.
    * The [example files](http://www.argos-sim.info/examples.php) provided by the official ARGoS website use the same file and folder structure.
        * HINT: These example files demonstrate how ARGoS can implement several common tasks done with robotics simulations.

2. From the Terminal, use the following commands to compile the iAnt CPFA code:

  ```
  $ cd iAnt-ARGoS-master  # go into the iAnt-ARGoS directory
  $ cd build              # go into the build directory
  $ cmake ..              # setup compilation with cmake
  $ make                  # compile the iAnt CPFA code
  $ cd ..                 # get out of the build directory
  ```

    Shell scripts can be used to automate this process, especially if you choose to run experiments without the GUI and visualization.

3. Launch ARGoS with the XML configuration file for your system:

  * for Linux systems:
    ```
    $ argos3 -c experiments/iAnt_linux.argos
    ```

  * for Mac systems:
    ```
    $ argos3 -c experiments/iAnt_mac.argos
    ```

  See the [XML Configuration File](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File) page for more detailed information about the parameters you can set and how they affect the simulation.

  NOTE: Both Linux and Mac platforms essentially use the same XML file. However, one important difference is that Linux compiles *.so files and Mac compiles *.dylib files. This difference is noted in the [\<loop_functions>](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File#loop_functions) and [\<iAnt_controller>](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File#controllers-iant_controller) tags when defining the directory to these library files. The file type is required in these definitions.