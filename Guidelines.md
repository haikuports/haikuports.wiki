Guidelines
================================

This page discusses some of HaikuPorts' guidelines.

Layout
--------------------------------

The layout of HaikuPorts mirrors the layout used by [Gentoo Portage](http://www.gentoo-portage.com/). When adding a new port to HaikuPorts, be sure to create a new directory for it under the matching parent directory that was used on Gentoo Portage. If there isn't one on there then find the one that it fits the best under.

There are a few exceptions to this. One of them is Qt, which Gentoo labels as `qtcore`. Our package contains all of the Qt modules, whereas Gentoo's really does only have the QtCore module. The HaikuPort for Qt is called `libqt4` instead.
