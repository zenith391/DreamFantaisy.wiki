## LynxOS Routine
### Version 0.1
At boot, LynxOS does thoses operations:
1. Intialize base functions (require, dofile, shutdown, exists, etc.)
2. Load the CLI (at Lynx/system/cmd.itf) in memory
3. Boot the CLI.
4. Register the screensaver events

Then, it does a routine repeating itself every 16ms consisting of, in order:

1. Check if it should show up the screensaver.
* If yes:
  * Switchs to screensaver gpu mode.
  * Renders the screensaver
* If no:
  * Increase the counter variable
  * Updates the current interface (CLI or GUI)
2. Performs driver events. (input mouse and keyboard)
3. Process graphical operations registered in SpeedX library.
4. Finally, sleep 16ms

Then, if an unexpected error happens, it will do the following:
1. Inform to do Guru Meditation
2. Let the error go thru the computer, which will stops immediatly and report error to DreamFantaisy.