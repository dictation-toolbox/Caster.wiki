Sorcery is not intended for use with Windows Speech Recognition, but it will mostly work with it. Any of the Natlink functions will have to be disabled, and the following will have to be added, probably at the bottom of _general.py.

    while True:
        pythoncom.PumpWaitingMessages()
        time.sleep(.1)