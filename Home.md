Welcome to the PVMismatch wiki!

Please use these pages to engage in discussion about PVMismatch.

# Roadmap
The most pressing items on the PVMismatch roadmap are as follows:

1. Integration with PVLIB-Python. The key to this will be creating an abstract `PVcell` so that backend can be set by the user. This would allow the PVLIB-Python 5-parameter model to be used instead of the current 2-cell model already in PVMismatch.
2. Fixing bugs. There are a few bugs in PVMismatch that aren't blockers, just a PITA.
3. Speed improvements. There are some pending enhancement ideas that need further fleshing and dev.

# Tips and Tricks
The following tips may help you avoid any known issues and eek out some more performance.

1. Create a new `pvsys = pvsystem.PVsystem()` to set all cells to a new ambient irradiance instead of `pvsys.setSuns()`. As system size grows, `setSuns()` is slower and slower, but creating a new system is always about 0.5[s] thanks to cheap copies.
2. what?
