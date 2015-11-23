# PyQt5

Python-binding of the well-known Qt (v5) library.

## Advantages

* Active project
* Widely used
* Good looking, native look and feel
* matplotlib adapter

## Disadvantages

* It's very easy to crash the Python interpreter if the Qt API is not used correctly. See
  * [PyQt. How to shoot yourself in the foot.](http://enki-editor.org/2014/08/23/Pyqt_mem_mgmt.html)
  * [What are good practices for avoiding crashes / hangs in PyQt?](http://stackoverflow.com/questions/11945183/what-are-good-practices-for-avoiding-crashes-hangs-in-pyqt)
* On Windows, such crashes doesn't even print a stack trace nor can they be debugged, because the actual Qt code is native.

# Kivy

* see http://kivy.org/#home
* see http://kivy.org/docs/gettingstarted/intro.html


## Advantages

* Modern look and feel, multi-touch capable
* All platforms, including iOS and Android(!)
* Very active project
* matplotlib backend available (with limitations), see https://github.com/kivy-garden/garden.matplotlib

## Disadvantages

* Bulky widgets, designed to be touched, made for mobiles and tablets.
  Seems not well suited to design complex UIs.
* No real Desktop features like main and context menues, tool bars, tool tips.
* Mobile-like look and feel (this can be a pro and a con).

# wxPython

See http://www.wxpython.org/index.php

## Advantages

* Native look and feel and Windows, Max OS X

## Disadvantages

* Only for Python 2.x

