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