Author: [Oliver Lipkau](https://github.com/lipkau)  

![KeepAlive](https://github.com/lipkau/ol.modules/wiki/images/KeepAlive_Overview.png)

## Description
It is quite frustrating when you are presenting something on your computer _(ie: Powerpoint presentation with some great animation 👍 )_ and then that ScreenSaver kicks in; then you have to unlock the computer again...  
Well. I have always had this annoyance with the computers at work.
That's how I decided to have a custom script that will keep the computer from going asleep or activates the ScreenSaver - but only when it really matter.
So here you go. If you want to keep the computer from idling, it's might be helpful.

#### Behind the Scenes 
What the script does, is to measure for how long the computer has been idle _(no mouse movement or keyboard interaction)_.
Only when it reaches the value defined in the _a2 UI_, it will activate and deactivate the <kbd>ScrollLock</kbd> key.

#### Default Settings
* Interval: _10 minutes_
* Pause/Resume hotkey: <kbd>win</kbd>+<kbd>F12</kbd>
* Enabled by default: _activated_
