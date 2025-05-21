---
layout: wiki
---

# Technical documentation

This section targets people who wish to know more about how VirtualBox works inside, including software developers that either wish to incorporate VirtualBox into their products by programming its APIs or learn about it in order to contribute to its development, or users who want to investigate a problem with VirtualBox in greater depth. (If you are only looking for information on how to download and run VirtualBox, see the [End-user documentation page](End-user_documentation) instead.)

Please feel free to send documentation patches to the vbox-dev [mailing list](Mailing_lists).

Getting started:

 * The [SDK Programming Guide](http://download.virtualbox.org/virtualbox/SDKRef.pdf) of the current VirtualBox release ([API reference](/sdkref/index.html))
 * [Build instructions](Build_instructions)
 * [How to install and run a VirtualBox build](VBoxInstallAndRun)
 * [Binaries overview](Binaries_overview)
 * [Source code organization](Source_code_organization)
 * [VirtualBox architecture](VirtualBox_architecture)
 * [Frequently Asked Questions (FAQ) for developers](Developer_FAQ)

Development:

 * [The VirtualBox/IPRT logging facility](VBoxLogging)
 * [Debug logging of VBoxSVC and Qt GUI](VBoxMainLogging)
 * [Porting VirtualBox to a new platform](Porting_VirtualBox)
 * [Notes from cross-building the Solaris Additions on Linux](SolarisCrossCompiler)
 * [3D pass-through support for X11 guests](X11Guest3D)
 * [Mechanics of host-guest dynamic resizing](Guest_resizing)
 * [Keyboard handling on X11-based host systems](X11Keyboard)

Debugging:

 * [How to enable additional Guest Additions logging](AdditionsLogging)
 * [How to provide a core dump](Core_dump)
 * [Investigating audio problems](AudioDebug)
 * [Investigating drag and drop problems on guests and hosts](DnDDebug)
 * [Investigating shared clipboard problems on X11 guests or hosts](X11Clipboard)
 * [Investigating problems with mouse input in VirtualBox](MouseInput)
 * [Investigating problems with keyboard input in VirtualBox](KeyboardInput)
 * [Investigating generic problems with the Linux Guest Additions](LinuxAdditionsDebug)
 * [Investigating problems with dynamic resizing](DynamicResizingDebug) (X11/Wayland guests only for now)

# Regression testing:

These pages contain lists of things worth testing for regressions - notably areas where regressions happened in the past - in new releases of VirtualBox or test builds.  Interesting for people making changes to the code or for volunteers trying to improve the overall code quality.  Very incomplete so far, but it will hopefully grow.

 * [Testing graphics in X11 guests](https://www.virtualbox.org/browser/vbox/trunk/src/VBox/Additions/x11/vboxvideo/README.testing)
 * [Testing the Linux installers](https://www.virtualbox.org/browser/vbox/trunk/src/VBox/Installer/linux/README.testing)

Miscellaneous:

 * [Translating VirtualBox (I18N)](Translating)
 * [Some helpful network tips](Network_tips)
