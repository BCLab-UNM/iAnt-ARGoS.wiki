# How To: XML Configuration File

(under construction)

ARGoS accepts a user defined XML file as input in order to set up variables for an experiment.

## Key Features Organized by XML Tags

### \<framework> \<experiment>

    <!-- FRAMEWORK -->
    <framework>
        <experiment length="1800" ticks_per_second="16" random_seed="1337"/>
    </framework>

1. **length**

    length of the experiment in seconds (0 = no time limit)

2. **ticks_per_second**

    frames per second in the graphical user interface

3. **random_seed**

    seed for random number generator (used for food placement, etc)

### \<controllers> \<iAnt_controller> \<params> \<CPFA>

## The Nitty-Gritty