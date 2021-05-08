Welcome to the NARS-Python wiki!

Use _Config.py_ to configure the NARS system parameters (buffer sizes, attentional parameters, etc.).

Set the Global variables (in _main.py_, not _Global.py_) to configure the software itself, for example to enable or disable GUI. NARS runs much faster with GUI disabled since the GUI is updated on the main thread; the GUI should only be used for debugging and convenience purposes.