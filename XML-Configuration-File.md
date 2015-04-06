(under construction)

ARGoS accepts a user defined XML file as input in order to set up variables for an experiment.

## Features Organized by XML Tags

1. \<framework>
    1. [\<experiment>](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File#framework-experiment)
2. \<controllers>
    1. [\<iAnt_controller>](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File#controllers-iant_controller)
        1. \<actuators>
            1. \<differential_steering>
        2. \<sensors>
            1. \<footbot_proximity>
            2. \<positioning>
        3. \<params>
            1. [\<CPFA>](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File#controllers-iant_controller-params-cpfa)
3. [\<loop_functions>](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File#loop_functions)
    1. \<simulation_settings>
    2. \<random_distribution_0>
    3. \<cluster_distribution_1>
    4. \<powerLaw_distribution_2>
4. arena
    1. floor
    2. distribute
        1. position
        2. orientation
        3. entity
            1. foot-bot
                1. controller
5. physics_engines
    1. dynamics2d
6. media
    1. led
7. visualization
    1. qt-opengl
        1. camera
        2. user_functions

### \<framework> \<experiment>

    <framework>
        <experiment length="1800" ticks_per_second="16" random_seed="1337"/>
    </framework>

| Variable | Data Type | Description |
|:---------|:----------|:------------|
| length | unsigned long int | length of the experiment in seconds; NOTE: zero length sets no time limit, the simulation will run until stopped manually (i.e., do not set to zero without GUI) |
| ticks_per_second | double | frames per second in the graphical user interface |
| random_seed | unsigned long int | seed for random number generator |

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<controllers> \<iAnt_controller>

    <controllers>
        <iAnt_controller id="iAnt_c" library="build/controllers/libiAnt_controller.so">
            ...
        </iAnt_controller>
    </controllers>

| Variable | Description |
|:---------|:------------|
| id | Arbitrary string ID used by ARGoS to identify this controller object. |
| library | Relative to where ARGoS is run via the command line, this is the location in the file system of the shared object file (or dynamic library on Mac) for compiled iAnt_controller class code. |

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<controllers> \<iAnt_controller> \<actuators> \<differential_steering>

    <controllers>
        <iAnt_controller ... >
            <actuators>
                <differential_steering implementation="default"/>
            </actuators>
            ...
            ...
        </iAnt_controller>
    </controllers>

| Variable | Value | Description |
|:---------|:------|:------------|
| implementation | "default" | Do not change. Sets the default implementation for the actuator that changes the robot's speed. |

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<controllers> \<iAnt_controller> \<sensors> \<footbot_proximity>

    <controllers>
        <iAnt_controller ... >
            ...
            <sensors>
                <footbot_proximity implementation="default" show_rays="false"/>
                ...
            </sensors>
            ...
        </iAnt_controller>
    </controllers>

| Variable | Value | Description |
|:---------|:------|:------------|
| implementation | "default" | Do not change. Sets the default implementation for the sensor that detects collisions. |
| show_rays | "false" | Graphically displays collision detection in the GUI: set to "true" to turn this on. |

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<controllers> \<iAnt_controller> \<sensors> \<positioning>

    <controllers>
        <iAnt_controller ... >
            ...
            <sensors>
                ...
                <positioning implementation="default"/>
            </sensors>
            ...
        </iAnt_controller>
    </controllers>

| Variable | Value | Description |
|:---------|:------|:------------|
| implementation | "default" | Do not change. Sets the default implementation for the positioning sensor, i.e. the robot's compass. |

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<controllers> \<iAnt_controller> \<params> \<CPFA>

    <controllers>
        <iAnt_controller ... >
            ...
            <params>
                <CPFA pheromoneRate="10"
                      pheromoneDecayRate="0.01"
                      travelGiveupProbability="0.999999"
                      siteFidelityRate="10"
                      informedSearchDecay="0.001"
                      searchRadius="1.0"
                      searchStepSize="0.08"
                      distanceTolerance="0.1"
                      searchGiveupProbability="0.000001"
                      angleTolerance="22.5"
                      maxRobotSpeed="16.0"
                      uninformedSearchCorrelation="13.25"/>
            </params>
        </iAnt_controller>
    </controllers>

| Variable | Value Range | Description |
|:---------|:------------|:------------|
| pheromoneRate | never_[0.0,20.0]_always | probability of laying a pheromone |
| pheromoneDecayRate | slow_[0.0,1.0]_fast | exponential decay rate |
| travelGiveupProbability | low_[0.0,1.0]_high | probability of giving up on traveling |
| siteFidelityRate | never_[0.0,20.0]_always | probability of using site fidelity |
| informedSearchDecay | slow_[0.0,1.0]_fast | exponential decay rate |
| searchRadius | double | radius (in meters) where iAnt checks for nearby food after picking up food |
| searchStepSize | double | distance (in meters) traveled per step during search before turning |
| distanceTolerance | double | distance (in meters) before the robot detects collisions |
| searchGiveupProbability | low_[0.0,1.0]_high | probability of giving up on searching |
| angleTolerance | double (degrees) | angle used for collision detection calculations; input in XML is in degrees which is translated into radians for use within the sim |
| maxRobotSpeed | double | robot speed used in simulation; the robot will either be stopped or turning/moving at this speed only |
| uninformedSearchCorrelation | double (degrees) | maximum angle range robot can turn between steps during search; input in XML is in degrees which is translated into radians for use within the sim |

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<loop_functions>

    <loop_functions library="build/loop_functions/libiAnt_loop_functions.so"
                    label="iAnt_loop_functions">
        ...
    </loop_functions>

| Variable | Description |
|:---------|:------------|
| library | Relative to where ARGoS is run via the command line, this is the location in the file system of the shared object file (or dynamic library on Mac) with compiled iAnt_loop_functions class code. |
| label | Arbitrary string label that the ARGoS simulator uses as an ID for this loop functions object. |

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<loop_functions> \<simulation_settings>

    <loop_functions ... >
        <simulation_settings     variableSeed="1"
                                 outputData="1"
                                 nestPosition="0.0, 0.0"
                                 nestRadius="0.5"
                                 foodRadius="0.05"
                                 foodItemCount="100"
                                 foodDistribution="2"/>
        ...
    </loop_functions>

| Variable | Value | Description |
|:---------|:------|:------------|
| variableSeed | 0[off] or 1[on] only | When running multiple experiments in a row, this variable will increment the random seed by 1 each time the GUI is reset. |
| outputData | 0[off] or 1[on] only | When running ARGoS, set this flag if you want the results appended to an output file. This file is named iAntTagData.txt. If the file doesn't exist, it is created in the directory where you run ARGoS; otherwise, the current file is appended to with new data each time an experiment is run. |
| nestPosition | x[double], y[double] | Sets the (X,Y) coordinate for the center of the nest in the arena. |
| nestRadius | double | Sets the radius of the nest from its (X,Y) position. |
| foodItemCount | unsigned int | Sets the number of food items to be placed on the map. |
| foodDistribution | 0, 1, 2 only | Sets the food distribution to be used. 0 = random, 1 = clustered, 2 = power law. |

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<loop_functions> \<random_distribution_0>

    <loop_functions ... >
        <simulation_settings     ...
                                 ...
                                 foodDistribution="0"/>
        <random_distribution_0/> <!-- no settings for this distribution -->
        ...
    </loop_functions>

No settings currently exist for this distribution. However, in the future the foodItemCount variable from <simulation_settings> should be moved here as a parameter.

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<loop_functions> \<cluster_distribution_1>

    <loop_functions ... >
        <simulation_settings     ...
                                 ...
                                 foodDistribution="1"/>
        <cluster_distribution_1  numberOfClusters="10"
                                 clusterWidthX="3"
                                 clusterLengthY="3"/>
        ...
    </loop_functions>

| Variable | Value | Description |
|:---------|:------|:------------|
| numberOfClusters | unsigned int | The total number of uniform clusters to place in the arena. |
| clusterWidthX | unsigned int | The width of the cluster. |
| clusterLengthY | unsigned int | The length of the cluster. |

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<loop_functions> \<powerLaw_distribution_2>

    <loop_functions library="build/loop_functions/libiAnt_loop_functions.so"
                    label="iAnt_loop_functions">
        <simulation_settings     ...
                                 ...
                                 foodDistribution="2"/>
        ...
        <powerLaw_distribution_2 powerRank="4"/>
    </loop_functions>

The power rank distribution places tags in variable pile sizes according to the following formula.

| Rank | Tags Placed | Piles Placed |
|:-----|:------------|:-------------|
| 0 | 0 | 0 |
| 1 | 1 | 1 |
| 2 | 8 | [1]2x2, [4]1x1 |
| 3 | 48 | [1]4x4, [4]2x2, [16]1x1 |
| 4 (default) | 256 | [1]8x8, [4]4x4, [16]2x2, [64]1x1 |
| 5 | 1280 | [1]16x16, [4]8x8, [16]4x4, [64]2x2, [256]1x1 |
| n | sum(4^i*2^[2(n-i+1)]); from i=0,...,(n - 1) | [4^0]2^(n-1)x2^(n-1), [4^1]2^(n-2)x2^(n-2), ..., [4^(n-1)]2^0x2^0 |

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<arena>

    <arena size="10.0, 10.0, 0.0" center="0.0, 0.0, 0.0">
        ...
    </arena>

| Variable | Value | Description |
|:---------|:------|:------------|
| size | double, double, double | Length x Width x Height; The size of the arena for the simulation. Typically, it isn't necessary to change the Height value from 0.0. |
| center |||

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<arena> \<floor>

    <arena size="10.0, 10.0, 0.0" center="0.0, 0.0, 0.0">
        <floor id="floor" source="loop_functions" pixels_per_meter="50"/>
        <distribute>
            <position method="uniform" min="-1, -1, 0" max="1, 1, 0"/>
            <orientation method="gaussian" mean="0, 0, 0" std_dev="360, 0, 0"/>
            <entity quantity="6" max_trials="200">
                <foot-bot id="fb">
                    <controller config="iAnt_c"/>
                </foot-bot>
            </entity>
        </distribute>
    </arena>

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<arena> \<distribute> \<position>

    <arena size="10.0, 10.0, 0.0" center="0.0, 0.0, 0.0">
        <floor id="floor" source="loop_functions" pixels_per_meter="50"/>
        <distribute>
            <position method="uniform" min="-1, -1, 0" max="1, 1, 0"/>
            <orientation method="gaussian" mean="0, 0, 0" std_dev="360, 0, 0"/>
            <entity quantity="6" max_trials="200">
                <foot-bot id="fb">
                    <controller config="iAnt_c"/>
                </foot-bot>
            </entity>
        </distribute>
    </arena>

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<arena> \<distribute> \<orientation>

    <arena size="10.0, 10.0, 0.0" center="0.0, 0.0, 0.0">
        <floor id="floor" source="loop_functions" pixels_per_meter="50"/>
        <distribute>
            <position method="uniform" min="-1, -1, 0" max="1, 1, 0"/>
            <orientation method="gaussian" mean="0, 0, 0" std_dev="360, 0, 0"/>
            <entity quantity="6" max_trials="200">
                <foot-bot id="fb">
                    <controller config="iAnt_c"/>
                </foot-bot>
            </entity>
        </distribute>
    </arena>

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<arena> \<distribute> \<entity> \<foot-bot>

    <arena size="10.0, 10.0, 0.0" center="0.0, 0.0, 0.0">
        <floor id="floor" source="loop_functions" pixels_per_meter="50"/>
        <distribute>
            <position method="uniform" min="-1, -1, 0" max="1, 1, 0"/>
            <orientation method="gaussian" mean="0, 0, 0" std_dev="360, 0, 0"/>
            <entity quantity="6" max_trials="200">
                <foot-bot id="fb">
                    <controller config="iAnt_c"/>
                </foot-bot>
            </entity>
        </distribute>
    </arena>

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<arena> \<distribute> \<entity> \<foot-bot> \<controller>

    <arena size="10.0, 10.0, 0.0" center="0.0, 0.0, 0.0">
        <floor id="floor" source="loop_functions" pixels_per_meter="50"/>
        <distribute>
            <position method="uniform" min="-1, -1, 0" max="1, 1, 0"/>
            <orientation method="gaussian" mean="0, 0, 0" std_dev="360, 0, 0"/>
            <entity quantity="6" max_trials="200">
                <foot-bot id="fb">
                    <controller config="iAnt_c"/>
                </foot-bot>
            </entity>
        </distribute>
    </arena>

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<physics_engines> \<dynamics2d>

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<media> \<led>

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<visualization> \<qt-opengl> \<camera> \<placement>

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<visualization> \<qt-opengl> \<user_functions>

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)