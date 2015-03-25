(under construction)

ARGoS accepts a user defined XML file as input in order to set up variables for an experiment.

## Key Features Organized by XML Tags

### \<framework> \<experiment>

    <!-- FRAMEWORK -->
    <framework>
        <experiment length="1800" ticks_per_second="16" random_seed="1337"/>
    </framework>

* **length = value**

    where value = length of the experiment in seconds (0 = no time limit)

* **ticks_per_second = value**

    where value = frames per second in the graphical user interface

* **random_seed = value**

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

* **pheromoneRate = value**

    where value = probability of laying a pheromone, \(never)-[0.0, 20.0]-\(always)

* **pheromoneDecayRate = value**

    where value = exponential decay rate, \(slow)-[0.0, 1.0]-\(fast)

* **travelGiveupProbability = value**

   where value = probability of giving up on traveling, \(low)-[0.0, 1.0]-\(high)

* **siteFidelityRate = value**

    where value = probability of using site fidelity, \(never)-[0.0, 20.0]-\(always)

* **informedSearchDecay = value**

    where value = exponential decay rate, \(slow)-[0.0, 1.0]-\(fast)

* **searchRadius = value**

    where value = radius (in meters) where iAnt checks for nearby food after picking up food

* **searchStepSize = value**

    where value = distance (in meters) traveled per step during search before turning

* **distanceTolerance = value**

    where value = distance (in meters) before the robot detects collisions

* **searchGiveupProbability = value**

    where value = probability of giving up on searching, \(low)-[0.0, 1.0]-\(high)

* **angleTolerance = value**

    where value = angle used for collision detection calculations; input in XML is in degrees which is translated into radians for use within the sim

* **maxRobotSpeed = value**

    where value = robot speed used in simulation; the robot will either be stopped or turning/moving at this speed only

* **uninformedSearchCorrelation = value**

    where value = maximum angle range robot can turn between steps during search; input in XML is in degrees which is translated into radians for use within the sim