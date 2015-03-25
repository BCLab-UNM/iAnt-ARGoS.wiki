(under construction)

ARGoS accepts a user defined XML file as input in order to set up variables for an experiment.

## Features Organized by XML Tags

1. \<framework>
    1. [\<experiment>](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File#framework-experiment)
2. \<controllers>
    1. [\<iAnt_controller>](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File#controllers-iant_controller)
        1. [\<actuators>](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File#controllers-iant_controller-actuators)
        2. [\<sensors>](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File#controllers-iant_controller-sensors)
        3. \<params>
            1. [\<CPFA>](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File#controllers-iant_controller-params-cpfa)

### \<framework> \<experiment>

    <framework>
        <experiment length="1800" ticks_per_second="16" random_seed="1337"/>
    </framework>

| Variable          | Description                                                     |
|:------------------|:----------------------------------------------------------------|
| length            | length of the experiment in seconds (0 = no time limit)         |
| ticks_per_second  | frames per second in the graphical user interface               |
| random_seed       | seed for random number generator (used for food placement, etc) |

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
| library | Relative to where ARGoS is run via the command line, this is the location in the file system of the shared object file (or dynamic library on Mac) with compiled iAnt_controller class code. |

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<controllers> \<iAnt_controller> \<actuators>

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<controllers> \<iAnt_controller> \<sensors>

[\[back to top\]](https://github.com/BCLab-UNM/iAnt-ARGoS/wiki/XML-Configuration-File)

### \<controllers> \<iAnt_controller> \<params> \<CPFA>

    <controllers>
        <iAnt_controller id="iAnt_c" library="build/controllers/libiAnt_controller.so">
            ...
            <params>
                <CPFA pheromoneRate="5"
                      pheromoneDecayRate="0.01"
                      travelGiveupProbability="0.999999"
                      siteFidelityRate="5"
                      informedSearchDecay="0.001"
                      searchRadius="1"
                      searchStepSize="0.08"
                      distanceTolerance="0.1"
                      searchGiveupProbability="0.000001"
                      angleTolerance="22.5"
                      maxRobotSpeed="16.0"
                      uninformedSearchCorrelation="13.25"/>
            </params>
        </iAnt_controller>
    </controllers>

| Variable          | Description                                                     |
|:------------------|:----------------------------------------------------------------|
| pheromoneRate           | probability of laying a pheromone, \(never)-[0.0, 20.0]-\(always)          |
| pheromoneDecayRate      | exponential decay rate, \(slow)-[0.0, 1.0]-\(fast)                         |
| travelGiveupProbability | probability of giving up on traveling, \(low)-[0.0, 1.0]-\(high)           |
| siteFidelityRate        | probability of using site fidelity, \(never)-[0.0, 20.0]-\(always)         |
| informedSearchDecay     | exponential decay rate, \(slow)-[0.0, 1.0]-\(fast)                         |
| searchRadius            | radius (in meters) where iAnt checks for nearby food after picking up food |
| searchStepSize          | distance (in meters) traveled per step during search before turning        |
| distanceTolerance       | distance (in meters) before the robot detects collisions                   |
| searchGiveupProbability | probability of giving up on searching, \(low)-[0.0, 1.0]-\(high)           |
| angleTolerance          | angle used for collision detection calculations; input in XML is in degrees which is translated into radians for use within the sim |
| maxRobotSpeed               | robot speed used in simulation; the robot will either be stopped or turning/moving at this speed only |
| uninformedSearchCorrelation | maximum angle range robot can turn between steps during search; input in XML is in degrees which is translated into radians for use within the sim |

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




  <loop_functions library="build/loop_functions/libiAnt_loop_functions.so"
                  label="iAnt_loop_functions">
    <simulation_settings     variableSeed="1"
                             outputData="1"
                             nestPosition="0.0, 0.0"
                             nestRadius="0.5"
                             foodRadius="0.05"
                             foodItemCount="0"
                             foodDistribution="2"/>
    <random_distribution_0/> <!-- no settings for this distribution -->
    <cluster_distribution_1  numberOfClusters="0"
                             clusterWidthX="0"
                             clusterLengthY="0"/>
    <powerLaw_distribution_2 powerRank="4"/>
  </loop_functions>