Author: [Oliver Lipkau](https://github.com/lipkau)  
Thanks to: Jim Biancolo and Wikipedia's Lists of Common Misspellings / [AHK help files](https://www.autohotkey.com/download/AutoCorrect.ahk)

[![AutoCorrect][1]  
_Click on the image to enlarge_ ![link][9]][2]

## Description
This module is supposed to provide help with common problems when typing.

* **AUto-COrrect TWo COnsecutive CApitals**  
As it is common to hit the second letter before releasing the <kbd>SHIFT</kbd> key, this automatically fixes two consecutive capital letters.  
This has some drawbacks:

  > - It will fix two lettered words that were supposed to be upper case (ie: `this OR that`)  
  > - It is controlled by a timer, so this also gets "fixed": `IfEqual` --> `Ifequal`

  [![AutoCorrect][3]  
  _Click on the image to enlarge_][4]

* **Extensive collection of typos**  
Vast collection of corrections of common misspellings.  
Don't bother about common typos anymore. This module automatically correct every spelling of `knwo` to `know`.

  [![AutoCorrect][5]  
  _Click on the image to enlarge_][6]

* **Append with custom entries**  
Add your own corrections to the collection by pressing a _hotkey_.

  [![AutoCorrect][7]  
  _Click on the image to enlarge_][8]

#### Default Settings
* AUto-COrrect TWo COnsecutive CApitals
  + Enabled: _yes_
  + Chars to be corrected: _abcdefghijklmnopqrstuvwxyz_
* Custom Entries
  + Hotkey: <kbd>WIN</kbd>+<kbd>H</kbd>
  + Auto Reload: _off_

[1]: images/thumbnail/AutoCorrect_Overview.png
[2]: images/AutoCorrect_Overview.png
[3]: images/thumbnail/AutoCorrect_Demo_TWoCApitals.gif
[4]: images/AutoCorrect_Demo_TWoCApitals.gif
[5]: images/thumbnail/AutoCorrect_Demo_Typos.gif
[6]: images/AutoCorrect_Demo_Typos.gif
[7]: images/thumbnail/AutoCorrect_Demo_AppendCustom.gif
[8]: images/AutoCorrect_Demo_AppendCustom.gif
[9]: images/link_16.png
