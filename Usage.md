There is no need to do anything else after the [installation](https://github.com/codelao/nvidia-replays-auto-enable/wiki/Install-or-uninstall#installation) - program will run only once upon each system startup. *Note that it will not re-enable replays more than once after startup.*

**Also, feel free to [report a bug](https://github.com/codelao/nvidia-replays-auto-enable/issues) or [submit your feedback to the author](https://forms.gle/B75rdbfKDPnoWwLaA).**

# Requirements
*Note that the application will NOT work if your system configuration doesn't meet any of them:*

- NVIDIA App is installed and correctly running in your system
- Overlay's hotkey is set to default *Alt+Z*
- Screen resolution is 1920x1080
- Screen has a standard color scheme
- All changes in `config.csv` (if you made any) were made according to the guidelines provided in the next section, and no other files were manually changed after the installation

# Count-in setup
*Most likely you don't need to care about this feature, added this just "in case".*

If you have a weak PC, NVIDIA App's overlay may launch too slow and you will get this error: *"NVIDIA App is either not installed or not running yet. Also, make sure that your overlay's hotkey is set to Alt+Z, otherwise, you will not be able to use this tool."* Note that this error may occur in multiple cases, so it doesn't necessarily mean that your problem lies in here.

In this case, you can extend the wait time (count-in) before tool will start the auto-enabling process. In order to do that, go to the application folder that was specified during the installation (C:\Program Files or C:\Users\user\AppData\Local\Programs by default), then open `config.csv` file. There you will only need to change the value under the "Count-in" key according to the desired amount of wait time in seconds. This value can be either an integer or a floating-point number from 0 (no count-in at all) up to 15 seconds. Please, don't change any other fields as this will lead to inevitable program crashes, so that you will no longer be able to use the application unless you reset or re-install it.

![example](https://i.imgur.com/XMTOvE7.png)