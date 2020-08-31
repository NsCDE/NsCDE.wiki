## Main

**Q: What is NsCDE?**

**A:** FVWM and general free software based reimplementation of Common Desktop Environment (CDE) ready made for everyday use. Retro look with features for tasks of the present day computing. In a way, serious manifestation of the alternative reality of the different desktop computing future.

**Q: Why NsCDE?**

**A:** Because flat design, slow and featureless interfaces designed by mimicking big players and their "modern" flat touchpad style are really bad in every way:
* Usability
* Features and Flexibility
* Performanse and Speed
* Stability
* Visual appearance without much choices for difference from the mainstream

That said, NsCDE is on the screen of UNIX and Linux X11 display what is [brutalism](https://en.wikipedia.org/wiki/Brutalist_architecture) in the architecture. Harsh, megalitic, strong and functional - not for everyone's taste. NsCDE does not try to satisfy everyone and does not pretend to be what everybody wants and likes.

**Q: What are the system requirements to install and run NsCDE?**

**A:** You will need:

* Linux or FreeBSD system. NetBSD, OpenBSD will probably do. NsCDE was tested on CentOS 7, Fedora 28-31, Debian, Ubuntu, Astra, Arch etc ...
* Xorg
* [FVWM](https://github.com/fvwmorg/fvwm) soon also [FVWM3](https://github.com/fvwmorg/fvwm3) 
* Korn Shell (ksh)
* Python 3
* Python modules: yaml, xdg, re, shutil, subprocess, fnmatch, getopt, time, platform, psutil, pwd, socket (most of them in core Python 3 already)
* ImageMagick (convert tool)
* PyQt5 or PyQt4
* Standard X11 tools (cpp, xrdb, xset, xrefresh, xprop, xdpyinfo, xterm)
* GNU sed and (e)grep
* [xdotool](https://github.com/jordansissel/xdotool)
* Various 3rd party open source and free software components ([xsettingsd](https://github.com/derat/xsettingsd), [stalonetray](http://stalonetray.sourceforge.net/), [xscreensaver](https://www.jwz.org/xscreensaver/download.html), [dunst](https://dunst-project.org/))

Plus:

* At least one CPU, not older than 20 years
* 256 MB physical memory
* 90 MB disk space for NsCDE, and approximately 500 MB for dependencies

Most of this dependencies are really easy to satisfy this days, and most if not all of the software can be polled from the package repositories of the operating systems used.

