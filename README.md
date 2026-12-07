# Comp-120-CapU-Project-2
The simon says Arduino project for Comp 120

## Overview
A simple Arduino based game. Simon Says is played by the player through the Arduino. The game initiates with 3 flashes, where the left and right LEDs at random illuminate. After the sequences is played, the player needs to use the left and right buttons to replicate the sequence played by the LED's. With each successful set of inputs, the game adds more to the sequence. This goes on until the max level of 100 inputs is reached, or the player fails.

## The Circuit
An Arduino R3 Uno is used as the base for this game, it's connected to a breadboard which houses all the components. Pins 8 and 9 are used to control the LED, while pins 2 and 3 are used to read inputs from the button, as well as pin 13 being used to control the piezo. This can be seen through the attached picture below: ![TinkerCad Simulation.png](https://github.com/St0rm-yy/Comp-120-CapU-Project-2/blob/main/TinkerCad%20Simulation.png) 
Which is also linked here if you'd like to take a closer look. ([TinkerCad Simulation.png](https://github.com/St0rm-yy/Comp-120-CapU-Project-2/blob/main/TinkerCad%20Simulation.png))

