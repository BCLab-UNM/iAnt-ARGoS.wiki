## iAnt-ARGoS Command Line Tutorial

ARGoS is run via the Terminal using the following command:

    $ argos3 -c local/path/to/XML/file.argos

| Command | Description |
|:--------|:------------|
| argos3  | The ARGoS simulator command. Currently on version 3. Assuming a correct installation of ARGoS, you should be able to run this command from anywhere on your system. Ideally, you would be running the simulator from within the iAnt-ARGoS folder downloaded from this repo. |
| -c FILE | REQUIRED to run a simulation, this command supplies ARGoS with an XML configuration file. |

### Additional Command Line Help

You can view additional ARGoS help information at any time by running the following command:

    $ argos3 -h

### Important Notes About File Output

ARGoS provides methods for data output to files. However, the primary way to collect data with this plugin is to set a data output flag in the XML configuration file.

The data recorded by this plugin includes:

1. time in minutes of the simulation
2. number of tags collected within the simulation's run time
3. the random number seed; used to repeat past experiments

In order to enable data file output, you must change the following flag in the ARGoS XML file:

    <!-- LOOP FUNCTIONS -->
    <loop_functions ...>
        <simulation_settings     ...
                                 outputData="1"
                                 ...
                                 .../>
        ...
        ...
    </loop_functions>

| Loop Functions Flag | Value | Effect |
|:--------------------|:------|:-------|
| outputData | 0 | No data file output is generated for the experiment. |
|            | 1 | After an experiment, ARGoS will create a file named iAntTagData.txt containing simulation run data. If this file was already created from a previous experiment, it will always be appended to. This file is always generated within the folder where ARGoS is run. |