## Main

**Q: What is NsCDE?**

**A:** FVWM and general free software based reimplementation of Common Desktop Environment (CDE) ready made for everyday use. Retro look with features for tasks of the present day computing. In a way, serious manifestation of the alternative reality of the different desktop computing future.

***

**Q: Why NsCDE?**

**A:** Because flat design, slow and featureless interfaces designed by mimicking big players and their "modern" flat touchpad style are really bad in every way:
* Usability
* Features and Flexibility
* Performanse and Speed
* Stability
* Visual appearance without much choices for difference from the mainstream

That said, NsCDE is on the screen of UNIX and Linux X11 display what is [brutalism](https://en.wikipedia.org/wiki/Brutalist_architecture) in the architecture. Harsh, megalitic, strong and functional - not for everyone's taste. NsCDE does not try to satisfy everyone and does not pretend to be what everybody wants and likes.

## Installation (WARNING: this section refers only to NsCDE PRIOR to 2.0, it mainly applicable for NsCDE 2.0, except individual system quirks)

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

***

**Q: Installer.ksh has a great amount of options. I have regular Linux system with non-patched FVWM 2.6.{7,8,9} how can I install NsCDE?**

**A:** Unpack release, or clone branch with git, enter NsCDE installation directory and run as root:\

`# ./Installer.ksh -w -n -i`

For upgrades, the calling procedure is:

`# ./Installer.ksh -w -n -u`

You don't need to uninstall old version when upgrading. Calling Installer.ksh with "-u" (see above) will do the job, and no garbage will be produced. It will be like a clean installation.

***

**Q: Installer throws errors about missing packages or Python modules**

**A:** Read this messages, and then use your favorite package manager (yum, apt, dnf, pacman, pkg ...) to install this dependencies.

***

**Q: Why is NsCDE using it's own paths for configuration files of X resources, Stalonetray and Xsettingsd, Dunst ... ?**

**A:** NsCDE provides this configuration files as templates. This files are partially or complitely managed by NsCDE Style Managers and applications. That said, all this files are in `$HOME/.NsCDE`, and overwriting of user's original configuration files for this programs is avoided. For whatever reason, user can choose not to use NsCDE provided configurations for one or more of this components, but it's own, which are then not managed by NsCDE.

***

**Q: I'm a bit concerned about running Installer.ksh. What does it do to my system?**

**A:** Installer is very modest and careful. It is doing this:

* Installs NsCDE into /opt/NsCDE, or where you told it with optional "-p" argument, or additionally with "-D" for packaging.
* Puts "nscde.desktop" txt/ini file definition into /usr/share/xsessions (on some systems like BSD, this is /usr/local/share/xsessions) for your display manager to be aware of it.
* Makes symbolic link to theme icon in /usr/local/share/icons called "NsCDE".

Uninstall procedure of the Installer.ksh will remove main installation directory, as well as xsession file and symlink. You can do it also manually.

***

**Q: I'm trying to install NsCDE on OpenIndiana Illumos, but even Installer.ksh cannot start.**

**A:** You will have to compile FVWM, ksh, xdotool, PyQt5 and optionally dunst, and xsettingsd. With IPS packaging system pkg command, you will have to install stalonetray, Python 3 (3.5 currently) module dependencies, imagemagick and the rese as usual.

* Set IPS packaging system to look for development packages: `pkg set-publisher -p http://pkg.openindiana.org/sfe-encumbered`

* Install build environment: `pkg install pkg://openindiana.org/metapackages/build-essential`

* Then, you need to compile Korn Shell. OpenIndiana's /bin/ksh is currently bugg and will segfault on any more serious script run, hang and rape CPU. With pkg(1) install meson build tool as requirement first. In /usr/bin move "ksh" into "ksh.orig" and place freshly compiled one in it's place. You will find Korn Shell here: https://github.com/att/ast/releases/download/2020.0.0/ksh-2020.0.0.tar.gz

* Then, install "scons" build system with pkg(1). You will need this for xsettingsd. When xsettingsd is compiled, there is no installation. You need to copy xsettingsd and dump_xsettings into /opt/local/bin and man pages in /opt/local/share/man/man1 or wherever you prefer. Just be sure you have that bin path in your X user's $HOME/.profile defined in a row with other paths on the system.

* [Dunst](https://github.com/dunst-project/dunst/archive/v1.5.0.tar.gz) installation is pretty much simple. Just edit config.mk and run make install.

* For PyQt5 install library/qt5 with pkg(1). PyQt5 can be obtained with `pip3.5 install PyQt5` - this will take a long time to compile all dependencies and C++ code.

* Compile and install [xdotool](https://github.com/jordansissel/xdotool/releases).

* Finally, compile [FVWM or FVWM3](https://github.com/fvwmorg) and install. Notice: if you are using FVWM 2.6.X, you should apply NsCDE patches for FvwmButtons(1) and FvwmScript(1) (see src/FvwmButtons_sunkraise_windowname_unified.patch and src/FvwmScript_XC_left_ptr.patch in NsCDE installation unpacekd directory) because LD_PRELOAD will not work in mixed 32 and 64 bit environment existing on SunOS 5.11 based systems. Even with LD_PRELOAD_32 and LD_PRELOAD_64 pointing to the different libraries, system will make warnings about unsecure library paths often. If you are using FVWM3, there is no worries about that.

* Make sure you have the usual essentials installed like xterm, stalonetray etc.

* Shutdown/Suspend/Reboot: Add this to your /etc/security/exec_xattr:

`Power Off On Suspend:suser:cmd:::/usr/sbin/shutdown:uid=0`
`Power Off On Suspend:suser:cmd:::/usr/bin/sys-suspend:uid=0`

* Shutdown/Suspend/Reboot: Add this to your /etc/security/prof_attr:

`Power Off On Suspend:::User power off reboot and suspend:help=NoHelp.help`

* Shutdown/Suspend/Reboot: Add this to your /etc/user_attr and replace "youruser" with your login name:

`youruser::::type=normal;profiles=Power Off On Suspend;auths=solaris.system.power.*;roles=root`

After that, you should be able to install NsCDE. Front panel clock and colorpicker help binaries for "i86pc" are provided with post-1.0rc28 NsCDE. but it is also easy to compile them. Log in at OpenIndiana Lightdm Display Manager by choosing "NsCDE" as a session (upper right corner) and start initial setup. At the end of all this, you have finally made SunOS great again (tm). :-)

***

**Q: On NetBSD and OpenBSD, I cannot get XDG Application submenus generated on Workspace Menu. What is wrong?**

**A:** Desktop menu generator fvwm-menu-desktop(1) expects /etc/xdg/menus hardcoded. However, on NetBSD, most of the installed software goes to /etc/pkg hierarcky. It is ok to change fvwm-menu-desktop(1) path in that python program, but this can be overwritten by the fvwm package update. The best approach would be to simply create empty /etc/xdg/menus directory. This will save fvwm-menu-desktop from error, and the rest of paths in XDG_DATA_DIRS as (re)defined by NsCDE will be processed.

***

**Q: On NetBSD there is system default Korn shell. Can it be used with NsCDE?**

**A:** No. This is actually pdksh, not ATT ksh93. Even ast-ksh from NetBSD 9.0/9.1 package has some issues (piped calls from FvwmScript segfaulting silently, Font Style Manager not working ...). You will need to download Korn shell, compile it and install in some appropriate way like /usr/local/bin. Make sure it is named "ksh93" or it is symlinked to that name, and /usr/local/bin in $PATH prior to starting NsCDE.

***

**Q: On OpenBSD there is system default Korn shell. Can it be used with NsCDE?**

**A:** No. This is actually pdksh, not ATT ksh93. Do `pkg_add ksh93` that one is the real and ok.

***

**Q: Are there any special requirements on non-Linux systems for installation?**

**A:** Installer.ksh will warn you. Basically, you need "gsed" or GNU sed package. It is available on all FreeBSD, OpenBSD, NetBSD, DragonFly BSD and OpenIndiana Illumos systems. On NetBSD you need GNU coreutils tail (gtail) command if you are using FVWM3 and "Watch Errors" menu item. On FreeBSD and DragonFly BSD, python3-3 meta-package must be installed, while on NetBSD, symlink to Python3 called "python3" must be present in $PATH.

This are some of the observed depenencies on non-Linux systems which must be satisfied for NsCDE to install and work:

* NetBSD:
   * Korn Shell must be built from source, pdksh is not ksh, and pkgsrc port version of real ksh is broken and core dumps
   * xsettingsd daemon is not in ports, and must be built from source
   * Package dependencies: fvwm py37-qt5, py37-yaml, py37-psutil, ImageMagick, xdotool, dunst, stalonetray, goodies: gkrellm, qt5ct, dejavu-ttf, sudo, gsed
   * Depending on display manager used or not used, $HOME/.xsession or $HOME/.xinitrc must be used to exec NsCDE. If sddm or some similar modern display manager is used with NsCDE xsession file installed, this will not be necessary.
   * Note: NetBSD is missing Qt5 style plugins package which contains GTK2 Qt5 engine. Qt5 applications will not be integrated in NsCDE color theme.
Good luck in compiling that ...

* OpenBSD:
   * fvwm must be compiled from source. Either fvwm3 (together with libbson) or fvwm2. The version of fvwm2 which is coming with OpenBSD is from the roman times, and the one from package collections is too old for NsCDE too. Minimal supported version of fvwm2 is 2.6.7 or fvwm3 1.0.2.
   * Package dependencies: fvwm py3-qt5, py3-yaml, py3-psutil, ImageMagick, xdotool, dunst, stalonetray, qt5styleplugins, ksh93, sudo, gsed
   * If default OpenBSD xenodm display manager is used, $HOME/.xsession or $HOME/.xinitrc must be used to exec NsCDE. If sddm or some similar modern display manager is used with NsCDE xsession file installed, this will not be necessary.

* FreeBSD:
   * Package dependencies: fvwm py37-qt5, py37-yaml, py37-psutil, ImageMagick, xdotool, dunst, stalonetray, qt5-style-plugins, sudo, gsed, ast-ksh
   * Depending on display manager used or not used, $HOME/.xsession or $HOME/.xinitrc must be used to exec NsCDE. If sddm or some similar modern display manager is used with NsCDE xsession file installed, this will not be necessary.

* DragonFly BSD:
   * stalonetray xdotool xsettingsd dunst py37-qt5 qt5ct qt5-style-plugins git py37-yaml py37-psutil py37-xdg xterm-359 ImageMagick7 ast-ksh fvwm python3 gsed sudo
   * Depending on display manager used or not used, $HOME/.xsession or $HOME/.xinitrc must be used to exec NsCDE. If sddm or some similar modern display manager is used with NsCDE xsession file installed, this will not be necessary.

* OpenIndiana / Ilummos / Solaris / SunOS:
   * See special section for this UNIX system couple Q/A blocks above

***

## Configuration and customization

**Q: How can I change default terminal emulator, file manager, editor and such?**

**A:** During initial setup, most of this default applications are asked and set for the user. However some are not and there is a need for changing this. Editing $FVWM_USERDIR/NsCDE.conf and setting appropriate FVWM InfoStore variables, rereading (Restart FVWM) will do the job. Fore example:

`InfoStoreAdd terminal mate-terminal`\
`InfoStoreAdd filemgr pcmanfm-qt`\
`InfoStoreAdd xeditor gvim`\
`InfoStoreAdd browser firefox`\
`InfoStoreAdd volumectrl pavucontrol-qt`\
`InfoStoreAdd xrandr arandr`\
`InfoStoreAdd calculator kcalc`

***

**Q: Window list font size is too big?**

**A:** Middle mouse button click on the root window will pop up Window List. Fonts on this list can be controled by the InfoStore variables. Values are either "small", "medium" or "large".

`InfoStoreAdd windowlist.fontsize large`\
`InfoStoreAdd windowlist.title.fontsize large`

***

**Q: How can I add new subpanels and/or panel columns of Front Panel?**

**A:** New panels can be added by quickly double-clicking empty places above icons on the Front Panel (try twice or more time). This will pop up Subpanel Settings dialog, where one can configure subpanel on/off state, width and name. New Front Panel launcher columns can be added with "Front Panel Controls" antry on the front panel Window Options Menu (small left top button) and then choosing "Number of Launchers ..." submenu. There can be from 0 up to 20 columns (depending on screen resolution). Default is 10 - 5 on the each side of the Workspace Manager.

***

**Q:  Can I change, move or add applets on the Front Panel?**

**A:** Yes. Unlike static icons, applets cannot by copied from subpanel to the main panel. You must edit $FVWM_USERDIR/FrontPanel.actions. See section 7. 1. FrontPanel.actions of the NsCDE manual.

***

**Q:  Subpanel width is too small and item names are exceeding space**

**A:** Open Subpanel, select left and only titlebar button, and from Window Operations Menu choose "Subpanel Settings" and change the value of the "Subpanel Title List Width". Unfortunately, there is no dynamic or automatic way of determining this. Maybe in the future there will be such option for FvwmButtons(1) to have dynamic width and height according to text size.

***

**Q:  Calendar applet and mail applet don't have any function when clicked**

**A:** There are a great number of Mail and not so great number of calendar applications out there. NsCDE FVWM functions f_Calendar and f_CheckMail can be written by the user in $FVWM_USERDIR/NsCDE-Functions.local to call some applications. There are even useful examples of how to select mail or calendar inside of Thunderbird in initial example of $FVWM_USERDIR/NsCDE-Functions.local.

***

**Q:  How can I change number of Workspaces and/or number of Pages?**

**A:** By using Workspaces and Pages Manager. It is available with

* Middle mouse button click on Workspace Manager in the middle of the Front Panel (turn off Num Lock for click to work!)
* On the Desktop Settings Subpanel (7) of the Front Panel.
* Workspace Menu -> Applications -> NsCDE menu

***

**Q:  Can I have setup with only Workspaces without Pages?**

**A:** In the Workspaces and Pages Manager put number of vertical and horizontal pages to 1. This will disable FVWM pages complitely and
NsCDE will remove related menus, Occupy Page helper dialog, adjust function of their icon to show global pager of workspaces etc.

***

**Q:  I want to have Pages, but I hate mouse on screen edge flipping page, how can I disable it?**

**A:** Open Style Manager (7th button on the Front Panel), open Window Style Manager, choose configuration section Page Edges, and then choose "Disable Page Change On Screen Edge" and press OK to reload and apply new configuration.

***

**Q:  How can I add or change default key bindings?**

**A:** By editing your $FVWM_USERDIR/NsCDE-Keybindings.local. Here, you can put your own keybinding definitions, clear existing with "-" and override them. See fvwm(1) "Mouse, Key & Stroke Bindings" section.

***

**Q:  I have a need for higher DPI and font DPI, what should I configure and where for a best results?**

**A:** There are two things we must distinguis here: screen DPI (xrandr --dpi X) and font DPI. While you can put "xrandr --dpi XXX" anywhere in your startup files, or conviniently in the ~/.NsCDE/Xset.conf to achieve better behaviour of some widgets and programs, font DPI is handled in a different way.\
You must use XFT_USE_DPI in your ~/.NsCDE/NsCDE.conf and set it to values of 96, 120, 144, or 192.
Values are:

* DPI 96 is 100% zoom
* DPI 120 is 125%
* DPI 144 is 150%
* DPI 192 is 200%

This are supported values. Default DPI is prevailing 96 DPI. When this environment variable is set, NsCDE will calculate and add some padding to font sizes, so using Font Style Manager under larger than 96DPI screen immediately after relogin and setting the font should automatically make font bigger and more readable on GTK (and sometimes QT without additional effort, see below), and as much as it is possible in the FvwmScript based apps without breaking their unflexible fixed nature. Some breakage in FvwmScript is still possible, specially under localized layout, and this is then subject of tuning in the future releases.

***

**Q:  How can I add application specific items in window menu (1st button on titlebar)?**

**A:** You may have noticed that most of the terminal applications have this additional "Wide Terminal" entry at the end of the Window Operations Menu. Window Operations Menu can be customized to add additional entries depending on the application which calls this menu with the first titlebar button. System wide configuration can be observed in the $NSCDE_ROOT/config/AppMenus.conf. File in the same format may be created as ~/.NsCDE/AppMenus.conf. The syntax is:

`WindowName,WindowResourceName,Visible Title,Action`

For example:

`Gcolor2,gcolor2,New Window,Exec exec gcolor2`

This will append "New Window" at the end of Window Operations Menu, but only on the windows of the gcolor2 tool.


***

**Q:  How can I made custom color theme (palette) or font set?**

**A:** Custom color theme is CDE palette file: set of 8 base color definitions from which top, bottom and select offsets are calculated. This color definitions, "dp" files can be found at $NSCDE_ROOT/share/palettes, and custom created can be put in ~/.NsCDE/palettes. When palettes are there, they are present on the palette list in Color Style Manager. This is manual way of creating color theme or palette file. GUI method is to open Color Style Manager and select some existing color theme which is similar to wished look, select one by one of 8 base colors and then press Modify button right of the color samples to fine tune RGB and HSV values. The result can then be saved as default "Custom" name which is by default kind of no-name handler proposed (and this will overwrite any prior same named palette in user's ~/.NsCDE/palette/Custom.dp) or named by new name, saved and applied.\
For font set the rules are the same: in Font Style Manager, if font lists are modified, the result can be saved as Custom, or some named font set. The result will end up in ~/.NsCDE/fontsets. Beware that editing fontset manually will apply changes only on FVWM parts of the visual applications, but this will not change ~/.gtkrc-2.0, ~/.config/gtk-3.0/settings.ini, ~/.config/qt5ct/qt5ct.conf, ~/.NsCDE/Dunst.conf, ~/.NsCDE/Xsettingsd.conf, ~/.NsCDE/Xdefaults.fontdefs and other custom resources.

***

**Q:  How can I use wallpapers instead of colorized tiled backdrops?**

**A:** Yes. Default set of photos can be downloaded from NsCDE-Photos repository, and this goes to $NSCDE_ROOT/share/photos, but custom photos can also be put in ~/.NsCDE/photos, where PNG files can be put manually or with "Add" button of the Backdrop Style Manager, when checkbox "Use photo or picture" is selected, which will change list above from tiled color-generated backdrops to photos. Selecting a photo is then per-workspace and is functioning in the same way as the backdrop, but this wallpapers are not pre-processed with theme colors like backdrops.

***

**Q:  What is the "Quick Menu" submenu in the Workspace menu?**

**A:** This is a simple entry and place holder for user to customize in ~/.NsCDE/NsCDE-Menus.local and make list of favorite, important or often used applications. In ~/.NsCDE/NsCDE-Menus.local almost ready made example of the m_QuickMenu menu is provided. Just uncomment it and edit to suit.

***

**Q:  I want to complitely disable graphical Local Pager on page or workspace change.**

**A:** InfoStoreAdd pageshowrootpager 0 in ~/.NsCDE/NsCDE.conf

***

**Q:  I want Solaris style Front Panel clock with the Globe and red hour/minute arrows white for seconds.**

**A:** See example on the 7.1 section of the NsCDE manual - third example.

***

## Possible problems and troubleshooting

**Q: It appears I cannot shutdown, reboot, suspend or hybernate the system, what is wrong?**

**A:** Every OS has various ways to make this tasks. Some of them require escalated system privileges and some don't for locally logged in users on the physical screen. For the former, sudo must be installed and properly configured to allow passwordless action for the nscde ACPI wrapper. See section of the 4.15 of NsCDE manual for details, and /opt/NsCDE/share/doc/examples/sudo/.

*** 
 
**Q: It appears that Qt applications are not picking up fontset changes. How can I solve this?**

**A:** Yes. Even when Color Style Manager puts GTK2 engine in ~/.config/Trolltech.conf for Qt4 and in ~/.config/qt5ct/qt5ct.conf for Qt5, color part of the theme is applied, but for font working, you must (often) sart qtconfig and/or qt5ct and press Apply button for already present entries in the Fonts tab. This will make a pause of 3-4 seconds, and then all already started and all newly started Qt applications will dinamically apply new font.

*** 
 
**Q: Some applications are missing titlebar and borders. I want to fix this.**

**A:** With standard FVWM Style overrides this can be in 99% situations overriden and applications forced to behave as user wants. However, there are some GNOME people with ideas about so called "client side decorations" this applications are giving hints to FVWM that they don't need titlebar, handles and borders, and generally appear unmanaged. Their interior controls are poor, and overal visual look and functionality usually heavily crippled.\
Luckily, [this guy, PCMan](https://github.com/PCMan/gtk3-nocsd) wrote small override library which is forcing GTK library to get back with CSD and request normal behaviour. Package gtk3-nocsd is even available on Debian and some other distributions to fix this. Read package instructions and apply this if you must use some of this applications seriously.
 
*** 
 
**Q: I'm using compton/compton-ng in combination with NsCDE. Sometimes FvwmScript apps popup menus are not refreshing correctly.** 

**A:** Edit your ~/.NsCDE/NsCDE.conf and put or uncomment

SetEnv NSCDE_REDRAW_WORKAROUND 1

Logout and login again.
 
*** 
 
**Q: ImageMagick and SVG (spotted on Debian): package libmagickcore-6.q16-6-extra should be deinstalled** 

**A:** While generating SVG menus,fvwm-menu-desktop will pick icons from /usr/share/applications/*.desktop files. On many SVG files it will call ImageMagick convert tool. This can block and hang on CPU forever, or until killed.

***

**Q: When I call the programs from the menu which requires root permission, they do not start at all.**

**A:** It seems that f_PolkitAgent function cannot find any known PolicyKit authentication agent. You should set `$[infostore.polkit.agent]` in the ~/.NsCDE/NsCDE.conf. Non-existent, but possible weird PATH example:
```
InfoStoreAdd polkit.agent /usr/local/libexec/mate/polkit-mate-authentication-agent-1
```

***

**Q: VirtualBox management GUI interface displays white text on white backgound under some CDE color palettes.**

**A:** This is a known problem. Not only for NsCDE GTK/QT theme component. See [original report](https://www.virtualbox.org/ticket/18258) and issue [#57](https://github.com/NsCDE/NsCDE/issues/57) how to workaround it.

***

## Tips and tricks

**Q: What is window geometry management in NsCDE?**

**A:** This is NsCDE only feature (as I'm aware) of manually saving some window's size and position for initial presentation on the page or workspace, but only if window of the same X class and resource is not already present on the page. With Window Operations Menu this dialog is called with "Save Geometry ..." or by pressing Meta+F6 while pointer and focus are on some window. This dialog will allow user to fine tune class and resource name, X and Y position, width and height (which are picked from the current defaults) before saving this properties. If window has already existing properties saved from before, they will be present to the user. Clearing with Clear button and saving empty fields will erase static geometry parameters for that particular application or window. Geometry parameters are dependent on screen resolution. This means if screen resolution changes, all windows parameters must be set from scratch for this new visual conditions. Going back to old resolution (for example local notebook screen vs external display of higher resolution) will again recognize window properties for this resolution. This properties are saved in user's ~/.NsCDE/GeoDB.ini, and can be edited manually with some caution.

***

## Misc

**Q: Is NsCDE available in other languages?**

**A:** NsCDE got at some late release candidate period, localization of FvwmScript applications, menus and other components has been implemented. There is croatian localizaction as the first one. Other translations can be easly made. See next question.

***

**Q: I want to contribute localization. Where to start?**

**A:** This can be made by going into $NSCDE_ROOT/share/locale/ and copying "hr" into <otherlanguage>. After that, all msgstr lines should be replaced with translations of msgid lines in english, and checking how this looks on the interface. See README.localization file which comes with NsCDE for details.

***

**Q: What is a Sandbox Mode?**

**A:** Sandbox Mode is FVWM InfoStore variable "InfoStoreAdd sandboxmode 1" in ~/.NsCDE/NsCDE.conf. This variable changes a lot. No workspaces or pages are provided, there is not much (if any) FvwmScript applications and features, no Front Panel, reduced Workspace Menu and almost no FVWM modules.\
This mode of working is intended for nested X servers like Xephyr, VNC or Spice connections to the one-application only isolated and virtualized environment, where security by virtualization and isolation is in place. Applications in this mode are usually borderless and have only title bar. On the other hand, X servers or other presentation clients on the host can be with only borders and handles, but without title bar. In that way, we get seamless complete NsCDE and FVWM window with parts of decorations inside nested server and virtual machine, and parts of the outside decorations on the host.

***

**Q: I want to make a package for my Linux distro or unix-like system. How can I make staged installation into for example /home/build/tmp**

**A:** By using "-D" flag of the Installer.ksh. This flag works only in non-interactive installation mode, which is reasonable for automatic building systems. An example:

`./Installer.ksh -D /home/build/root/nscde_package_root -w -n -i`
