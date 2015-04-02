## Experiments Tutorial

(under construction)

### Important Notes About File Output

ARGoS provides methods for data output to files. However, the primary way to collect data with this plugin is to set a data output flag in the XML configuration file.

The data recorded by this plugin includes:

1. time in minutes of the simulation
2. number of tags collected within the simulation's run time
3. the random number seed; used to repeat past experiments

To enable data file output, you must change the following flag in the ARGoS XML file:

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
|            | 1 | After an experiment, ARGoS will create a file named iAntTagData.txt containing simulation run data. If this file was already created from a previous experiment it will always be appended to. This file is always generated locally where ARGoS is run. |