#Ultrasound API

## Helper for the ultrasound module

The ultrasound helper class provides an interface to get distance or a relative value from the ultrasound sensor.

### Pins
Constants are provided in the pins module in the API so there is no need to know GPIO numbers.

    from discovery_bot import Ultrasound
    usound = Ultrasound()
    usound.read()           # Read a relative value between 0 - 100
    usound.get_distance()   # Get the distance of object in cm
