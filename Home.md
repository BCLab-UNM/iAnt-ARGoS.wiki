# Welcome to the iAnt-ARGoS wiki!

Please excuse the mess. This wiki is currently under construction, but the goal is to transform this wiki into a comprehensive and useful user manual for the iAnt-ARGoS plugin.

The first draft of the [XML Configuration File page](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File) is now complete! If you find any errors or have any questions please leave [a bug report](https://github.com/BCLab-UNM/iAnt-ARGoS/issues/new) on the repository page and I will make corrections and explanations where necessary.

## Frequently Asked Questions

[CPFA parameters]: https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File#controllers-iant_controller-params-cpfa
[number of robots]: https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File#arena-distribute-entity

|   |   |
|:--|:--|
| How do I edit CPFA parameters? | [CPFA Parameters] are passed into ARGoS via the XML configuration file. |
| How do I change the number of robots? | The [number of robots] in the simulation are adjusted via the XML configuration file. |

## TODO

1. enhance the [XML file tutorial](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File)
    * reorder description of output file to match order they are actually ouptut
    * a description of how tags are placed: explain how food distribution works
    * default parameters for .argos defined properly
        * IMPORTANT: stress the experiment time cannot = 0 (unlimited) when running w/o gui
2. [information](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B1%5D-Running-Experiments) on running experiments and useful flags
    * [documentation](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B1%5D-Running-Experiments#important-notes-about-file-output) on how to have output file generated, and a description of its contents
    * put this in run experiments: to change number of bots change quantity: <entity quantity="20" max_trials="200">
    * To turn off sim: COMMENT out viz in .xml .argos file

3. develop a schematic guide to the iAnt class structure
4. [installation guide](https://github.com/BCLab-UNM/iAnt-ARGoS#iant-argos), currently in the README.md of this repo
5. script tutorial for running argos
6. add guide for downloading ARGoS examples
7. comments in code!
    - make notes about grid allignment