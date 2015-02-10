#Servo API

## Base class for discovery bot servos

This provides a python interface to the server control software for the robot. This allows effective control of standard and continuous servos. It provides helper functions as a means to easily set the speed or angle of servos connected to the system.
 
### Create an instance of the servo class for control

    import discovery_bot
    
    # Initialise the camera
    servo0 = discovery_bot.Servo(discovery_bot.pins.SERVO_0)
    # Initialise the camera with a lock, this will throw an exception
    # if another process has a lock on the camera
    camera = Camera(discovery_bot.LOCK)

### Using the API
The capture function will only work if you have a lock on the camera. If another process is using the camera you will not gain a lock and the function will fail. The function will now throw an exception but rather return false. If you need the program to throw an exception if you fail to gain a camera lock you can do this while creating an instance of the class.

    camera.angle(20) # Set the angle of the camera in degrees (between 0-120)

    camera.capture() # Capture image with the camera

    camera.capture(20) # Capture 20 seconds of video
