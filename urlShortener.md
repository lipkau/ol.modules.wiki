Author: [Oliver Lipkau](https://github.com/lipkau)  
Thanks to: [Chris](https://github.com/ChrisS85) / [7plus](https://github.com/7plus/7plus)

[![urlShortener][1]][2]

## Description
This module allow you to shorten a long and unreadable URL into a "short URL" by hitting just one key combination.

You can choose the best fitting _hotkey_ to your daily use in the **a2's UI**. When you press this _hotkey_ and have a URL in your clipboard (Copied it <kbd>ctrl</kbd>+<kbd>c</kbd>), this module will convert this URL into a short form by using the service selected and will replace the clipboard content with this "short URL" and thus allowing you to paste it (<kbd>ctrl</kbd>+<kbd>v</kbd>) wherever you need it.

#### Default Settings
* Hotkey: <kbd>win</kbd>+<kbd>s</kbd>
* Service: _goo.gl_

#### Workflow
1. select the long URL with the cursor
2. copy it by pressing <kbd>ctrl</kbd>+<kbd>c</kbd>
3. press the _hotkey_ (default: <kbd>win</kbd>+<kbd>s</kbd>)
4. paste the short url by pressing <kbd>ctrl</kbd>+<kbd>v</kbd>

#### Services
There are several services that allow you to shorten a URL (`https://anysubdomain.mycompany.tdl/articles/2016/12/10/Name-of-the-article?sort=name&order=ascending#anchorName`) into a small URL.  
Commonly known services are:
* bit.ly
* goo.gl
* tny.im

_Currently `bit.ly` is not supported by this module, as it requires the user to authenticate with the service._

## Cross-Dependencies & Enhancements
* This module supports the a2's Proxy Settings (**add link to documentation, once it is available**)

[1]: images/thumbnail/urlShortener_Overview.png
[2]: images/urlShortener_Overview.png
