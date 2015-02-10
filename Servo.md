#Servo API

## Base class for discovery bot servos

This provides a python interface to the server control software for the robot. This allows effective control of standard and continuous servos. It provides helper functions as a means to easily set the speed or angle of servos connected to the system.
 
### Create an instance of the servo class for control

    import discovery_bot
    
    # Initialise the servo port 0
    servo0 = discovery_bot.Servo(discovery_bot.pins.SERVO_0)
    servo0.set_normalized_speed(100)  # Used to set a speed for continuous servos
    servo0.set_normalized_angle(90)   # Used to set an angle for regular servos

### Pins
Constants are provided in the pins module in the API so there is no need to know GPIO numbers.

    discovery_bot.pins.SERVO_0  # Same as discovery_bot.pins.SERVO_MOTOR_LEFT
    discovery_bot.pins.SERVO_1
    discovery_bot.pins.SERVO_2
    discovery_bot.pins.SERVO_3  # Same as discovery_bot.pins.SERVO_MOTOR_RIGHT

