# Exiting Kiosk
The kiosk application can be exited by plugging in a keyboard to the machine and hitting **Ctrl+Q** on the menu of the display application. This will take you back to the login screen.

# Logging In
In the bottom right (bottom left if rotated landscape) of the login screen there will be some text that says "Desktop Session: ...". Clicking this will bring up a drop down menu containing three options: 
* **Kiosk (Wayland)**
* **Plasma (Wayland)**
* **Plasma (X11)**

<img src="https://github.com/user-attachments/assets/0195610f-652e-42bb-ade1-e86b1c03c25d" alt="Desktop session drop down" width="300" height="400">

Choose **Kiosk (Wayland)** for the kiosk mode. Choose **Plasma (Wayland)** for the desktop mode. After selecting, type in password as normal to log in. 

Note: **Plasma (X11)** is another desktop mode using older software and likely will not provide a good touchscreen interface, only use if there are issues with **Plasma (Wayland)**.

# Updating Display Application
1. Log into desktop mode.
2. Navigate to the GitHub repo in the browser. It should be on the bookmarks toolbar in Firefox.
3. Navigate to the Releases section.
4. Download the executable for the latest release. It will be the file that does not have a file extension.

<img src="https://github.com/user-attachments/assets/a23ae684-901a-4f8c-9e45-ff2d13c9ac61" alt="The executable in the releases section on GitHub" width="450" height="600">

5. Open the file manager and navigate to the **Downloads** folder. Copy the executable file you just downloaded (Tap file to select and use **Ctrl+C** on keyboard to copy. Don't execute the file if asked).
6. Navigate to the **kioskapp** folder on the desktop. This is the folder where the executable used in the kiosk environment is located. 
7. Paste the executable into the folder (**Ctrl+V**). Overwrite if prompted. Ensure that the executable is named exactly **"cob-taylor-games"**.
8. Log out from desktop mode and log back into kiosk mode.

# Updating System
The system should be updated and restarted at least once a month. There are two ways to update the system:

## GUI (recommended)
1. Log into desktop mode.
2. Find the update icon in the system tray and click it. If it is not appearing in the tray you may need to click the arrow to show more.

<img src="https://github.com/user-attachments/assets/a9f0e25d-1bbb-4120-95e7-3a323933c578" alt="Update icon in system tray" width="600" height="450">

3. This will bring up the Discover software store on the update tab. Click "Update All" in the top right after it is finished loading.

<img src="https://github.com/user-attachments/assets/7afbfce9-c5e5-4f39-9900-d8f424d362b8" alt="Discover software store on update tab" width="600" height="450">

4. After the update has finished, restart the machine.

If there were any issues with this process, try the next option...

## Terminal (fallback)
1. Log into desktop mode.
2. Open the terminal application (called Konsole).
3. Run the command `sudo apt update && sudo apt upgrade`. Enter password if asked and hit **Y** and **enter** at all prompts.
4. After the update has finished, restart the machine.
