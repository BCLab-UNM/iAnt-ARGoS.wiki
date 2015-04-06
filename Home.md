# Welcome to the iAnt-ARGoS wiki!

Please excuse the mess. This wiki is currently under construction, but the goal is to transform this wiki into a comprehensive and useful user manual for the iAnt-ARGoS plugin.

The first draft of the [XML Configuration File page](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File) is now complete! If you find any errors or have any questions please leave [a bug report](https://github.com/BCLab-UNM/iAnt-ARGoS/issues/new) on the repository page and I will make corrections and explanations where necessary.

## Frequently Asked Questions

[CPFA parameters]: https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File#controllers-iant_controller-params-cpfa
[number of robots]: https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File#arena-distribute-entity
[random]: https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File#loop_functions-random_distribution_0
[clustered]: https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File#loop_functions-cluster_distribution_1
[power law]: https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File#loop_functions-powerlaw_distribution_2
[output file]: https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B1%5D-Running-Experiments#important-notes-about-file-output
[visualization]: https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File#visualization

|   |   |
|:--|:--|
| How do I edit CPFA parameters? | [CPFA Parameters] are passed into ARGoS via the XML configuration file. |
| How do I change the number of robots? | The [number of robots] in the simulation are adjusted via the XML configuration file. |
| How are food tags placed within the environment? | Currently three distribution schemes are available: [random], [clustered], and [power law]. |
| How do I generate an output file? | There is a flag in the ARGoS XML file that will produce an [output file] after an experiment or when ARGoS is stopped/reset. |
| How do I remove the GUI and visualization? | The GUI can be disabled by commenting out the [visualization] section of the XML file. |

## iAnt-ARGoS and Wiki TODO List

1. Enhance and maintain the [XML file tutorial](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B2%5D-XML-Configuration-File).
    1. Make sure all links work properly.
    2. Review and edit wiki pages for clarity and depth of information.
2. Write a [guide](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/%5B1%5D-Running-Experiments) on how to run experiments.
3. Write a schematic guide to the iAnt class structure.
4. Write a detailed [installation guide](https://github.com/BCLab-UNM/iAnt-ARGoS#iant-argos). Currently, the README.md of this repository contains a very brief version.
5. Write a script tutorial for running ARGoS and setting up multi-experiment runs.
6. Write a guide for downloading and using the ARGoS examples.
7. Document and comment ARGoS code!
    - Make notes about grid allignment: i.e., (X,Y) coordinate system is reversed and mirrored!