This page details the Linux system used on the kiosk machine; how it is set up and configured. In the event that there are issues with the Linux install on the machine or the entire machine needs to be reformatted, this can be used as a reference on how to restore the machine to its optimal state. **It is recommended that you have at least a basic knowledge of Linux systems (how to install and maintain them) before modifying any core parts of the machine's setup.** This article is written with that in mind.

# Overview

The machine is running **Debian Linux 12 "Bookworm"** with (only) the **KDE Plasma** desktop environment. The kiosk user is called **cobkiosk**, and the cobkiosk and root user passwords are the same (see Matt for the password). 

# Dependencies

Qt must be installed through the online installer. See [Installing Qt](https://github.com/dylondark/cob-taylor-games/wiki/Installing-Qt).

# Kioskapp Folder

Files for the game are stored in the **kioskapp** folder on the **Desktop** (full path `/home/cobkiosk/Desktop/kioskapp`). This folder is where the kiosk mode expects to find the executable, script to run the executable, and the files for the game. For more information see [General Usage Details](https://github.com/dylondark/cob-taylor-games/wiki/General-Usage-Details).

# Kiosk Environment

The kiosk environment is using the `kwin_wayland` Wayland compositor that comes preinstalled with the KDE desktop environment ([click here for more information](https://community.kde.org/KWin/Wayland)). 