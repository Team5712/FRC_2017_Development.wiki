## General Commands

#### Clear, ID = 404
Parameters: ID (constant = 404)

* ID - integer constant stationary at "404", the robot will see this unique ID and then clear commands from the command list

## Movement

#### Drive, ID = 1
Parameters: ID (constant = 1), leftPower (float), rightPower (float), delay (integer), encoderTick (integer). isShifted (bool)

* leftPower - float; the voltage to apply to the left motors
* rightPower - float; the voltage to apply to the right motors
* delay - integer; amount of time, in milliseconds, before the next command is to be received and processed
* encoderTick - integer; amount of ticks the robot should travel with the given power (optional?)
* isShifted - bool; are the gears shifted into low gear (true = low gear, false = high gear)




# Miscellaneous

Time-stamps on commands to synchronize the Jetson and RoboRio execution