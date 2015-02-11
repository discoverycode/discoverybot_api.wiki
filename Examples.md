### Ultrasound and movement

    from discovery_bot import Movement
    from discovery_bot import Ultrasound
    import discovery_bot
    robot = Movement()
    usound = Ultrasound()
    while True:
        if usound.read() < 90:
            robot.forward()
        else:
            robot.left()

### Lights and buzzer

    from discovery_bot import Light
    from discovery_bot import Buzzer
    red = Light(discovery_bot.pins.LED_RED)
    blue = Light(discovery_bot.pins.LED_BLUE)
    green = Light(discovery_bot.pins.LED_GREEN)
    buzzer = Buzzer()
    while True:
        red.on()
        buzzer.buzz(0.5)
        time.sleep(1)
        red.off()
        time.sleep(1)

    