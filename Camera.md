#Camera API

## Camera movement and control

This API provides an interface to control the camera mount angle and a way to control basic functions of the camera. You can use the API to take pictures and video with the camera and store it on SD card of the raspberry pi.
 
### Initialise the camera library

    from discovery_bot import Camera
    import discovery_bot
    
    # Initialise the camera
    camera = Camera()
    # Initialise the camera with a lock, this will throw an exception
    # if another process has a lock on the camera
    camera = Camera(discovery_bot.LOCK)

### Using the API
The capture function will only work if you have a lock on the camera. If another process is using the camera you will not gain a lock and the function will fail. The function will now throw an exception but rather return false. If you need the program to throw an exception if you fail to gain a camera lock you can do this while creating an instance of the class.

    camera.angle(20) # Set the angle of the camera in degrees (between 0-120)

    camera.capture() # Capture image with the camera

    camera.capture(20) # Capture 20 seconds of video
