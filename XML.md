# How To: XML Configuration File

(under construction)

ARGoS accepts a user defined XML file as input in order to set up variables for an experiment.

## Key Features Organized by XML Tags

### \<framework> \<experiment>

    <!-- FRAMEWORK -->
    <framework>
        <experiment length="1800" ticks_per_second="16" random_seed="1337"/>
    </framework>

1. **length = value**

    where value = length of the experiment in seconds (0 = no time limit)

2. **ticks_per_second = value**

    where value = frames per second in the graphical user interface

3. **random_seed = value**

    where value = seed for random number generator (used for food placement, etc)

### \<controllers> \<iAnt_controller> \<params> \<CPFA>

    <!-- CONTROLLERS -->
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

1. **pheromoneRate = value**

    where value = probability of laying a pheromone, \(never)-[0.0, 20.0]-\(always)

2. **pheromoneDecayRate = value**

    where value = exponential decay rate, \(slow)-[0.0, 1.0]-\(fast)

3. **travelGiveupProbability = value**

   where value = probability of giving up on traveling, \(low)-[0.0, 1.0]-\(high)

4. **siteFidelityRate = value**

    where value = probability of using site fidelity, \(never)-[0.0, 20.0]-\(always)

5. **informedSearchDecay = value**

    where value = exponential decay rate, \(slow)-[0.0, 1.0]-\(fast)

6. searchRadius

7. searchStepSize

8. distanceTolerance

9. searchGiveupProbability

10. angleTolerance

11. maxRobotSpeed

12. uninformedSearchCorrelation

### (under construction)

    <!-- CONTROLLERS -->
    <controllers>
        <iAnt_controller id="iAnt_c" library="build/controllers/libiAnt_controller.so">
            <actuators>
                <differential_steering implementation="default"/>
            </actuators>
            <sensors>
                <footbot_proximity implementation="default" show_rays="false"/>
                <positioning implementation="default"/>
            </sensors>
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

## The Nitty-Gritty