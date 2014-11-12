Sorcery is not intended for use with Windows Speech Recognition, but it will mostly work with it. Any of the Natlink functions will have to be disabled, and the following will have to be added in a Python file which loads everything.

    while True:
        pythoncom.PumpWaitingMessages()
        time.sleep(.1)