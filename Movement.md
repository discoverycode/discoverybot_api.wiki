###Movement API

## Control the movement of your robot

The movement API provides six simple methods of controlling the robots movement. The operation of the functions will depends on the parameters provided. The examples below will show you how different parameters will influence the operation of the API.
 
**Function Format**
This will move the robot forward at 100% speed and continue until you run _robot.stop()_. This method is asynchronous and will move on to the next line of code immediately.

    robot.forward()

Speed is a percentage, must be a number between 0-100. This works in the same way as the method above with the exception that you can vary the robot's speed.

    robot.forward(speed)

This function is synchronous and will only move to the next line of code after the amount of time specified in the _time_ parameter. When this function exits the robot will also be stopped so there is no need to do this manually. However this function is blocking so it is recommended you use threads when calling it. This function can handle a SIGTERM signal and will clean-up and stop the robot.

    robot.forward(speed, time)

## The API

Create an instance of the movement class

    import discovery_bot
    robot = discovery_bot.Movement()

Class methods that can be called from the class

    robot.move(speed_left=0, speed_right=0, time=None)

    robot.forward(speed=100, time=None)

    robot.backward(speed=100, time=None)

    robot.left(speed=100, time=None)

    robot.right(speed=100, time=None)

    robot.stop()