This page details the Linux system used on the kiosk machine; how it is set up and configured. In the event that there are issues with the Linux install on the machine or the entire machine needs to be reformatted, this can be used as a reference on how to restore the machine to its optimal state. **It is recommended that you have at least a basic knowledge of Linux systems (how to install and maintain them) before modifying any core parts of the machine's setup.** This article is written with that in mind.

# Overview

The machine is running **Debian Linux 12 "Bookworm"** with (only) the **KDE Plasma** desktop environment. The kiosk user is called **cobkiosk**, and the cobkiosk and root user passwords are the same (see Matt for the password). 

# Dependencies

Qt must be installed through the online installer. See [Installing Qt](https://github.com/dylondark/cob-taylor-games/wiki/Installing-Qt).

# Kioskapp Folder

Files for the game are stored in the **kioskapp** folder on the **Desktop** (full path `/home/cobkiosk/Desktop/kioskapp`). This folder is where the kiosk mode expects to find the executable, script to run the executable, and the files for the game. For more information see [General Usage Details](https://github.com/dylondark/cob-taylor-games/wiki/General-Usage-Details).

# Kiosk Environment

The kiosk environment is using the `kwin_wayland` Wayland compositor that comes preinstalled with the KDE desktop environment ([click here for more information](https://community.kde.org/KWin/Wayland)). 

The "Kiosk" profile on the login screen is defined in the file `/usr/share/wayland-sessions/kioskapp.desktop`. The contents of the file are as follows:
```
[Desktop Entry]
Exec=/usr/bin/bash -c "/home/user/Desktop/kioskapp/run.sh"
TryExec=/usr/bin/bash
Name=Kiosk
Type=Application
Comment=COB Taylor Display
DesktopNames=KDE
```
This file calls the `/home/user/Desktop/kioskapp/run.sh` script to run whenever the kiosk mode profile is selected and logged in. The `run.sh` script is defined as follows:
```
export XCURSOR_SIZE=0
export LD_LIBRARY_PATH=/home/user/Qt/6.8.1/gcc_64/lib/
cd /home/user/Desktop/kioskapp

while true; do
    /usr/bin/kwin_wayland --exit-with-session "env LD_LIBRARY_PATH=/home/user/Qt/6.8.1/gcc_64/lib/ ./cob-taylor-games -w" --no-lockscreen
    EXIT_CODE=$?

    if [ $EXIT_CODE -eq 0 ]; then
        break
    fi

    sleep 1
done
```
This is where the real magic happens for the kiosk mode. Let's break it down step by step. 

The lines `export XCURSOR_SIZE=0` and `export LD_LIBRARY_PATH=/home/user/Qt/6.8.1/gcc_64/lib/` define environment variables for the cursor size (which is 0 since we don't want to see the cursor) and the location of the Qt libraries to be used by the application. 

The line `cd /home/user/Desktop/kioskapp` changes the working directory to the folder containing the executable. 

Next we have an infinite loop. This loop repeatedly calls `/usr/bin/kwin_wayland --exit-with-session "env LD_LIBRARY_PATH=/home/user/Qt/6.8.1/gcc_64/lib/ ./cob-taylor-games -w" --no-lockscreen`, get it's exit code, and breaks out of the loop if the exit code was 0 (successful exit). Functionally, this loop automatically restarts the kiosk environment if it does not exit properly (like in the event of a crash). 

The line `/usr/bin/kwin_wayland --exit-with-session "env LD_LIBRARY_PATH=/home/user/Qt/6.8.1/gcc_64/lib/ ./cob-taylor-games -w" --no-lockscreen` calls the previously mentioned `kwin_wayland` Wayland compositor with the arguments `--exit-with-session` (exit the compositor when the program running in it exits), `"env LD_LIBRARY_PATH=/home/user/Qt/6.8.1/gcc_64/lib/ ./cob-taylor-games -w"` (path to our program with another defined environment variable for the Qt library path, and ``--no-lockscreen`` (disables the lock screen so you can't get locked out of the program).

# Settings

Since the `kwin_wayland` Wayland compositor is the same compositor used by the KDE Desktop Environment (used in "desktop mode"), settings you change in desktop mode will also affect the kiosk mode. 