After the Qt setup has finished, you should now have Qt Creator installed. Qt Creator is Qt's official IDE, and the recommended IDE for this project. This page shows how to configure Qt Creator for developing this program.

# Importing Project

1. Open Qt Creator. On first boot, you should be taken to the home screen. On the screen there should be a button that says **Create Project**. Click this.

![image](https://github.com/user-attachments/assets/ca45fcfe-65d3-4277-8833-c0b59db5fab2)

2. This will open a window for creating a project. Click **Import Project** in the leftmost box and **Git Clone** in the middle box, then proceed to the next screen. At this point, you will be asked to set up Git if you have not already.

![image](https://github.com/user-attachments/assets/2babb6e1-66ba-4ca2-a3f8-9f214a123aef)

***

## Setting Up Git

_If Qt Creator did not ask you to set up Git after choosing **Git Clone**, you can skip this section._

1. Click **Configure...**. This will open the version control settings on the Git tab.

![image](https://github.com/user-attachments/assets/dc86fb57-c345-4b23-9010-ed867102187f)

2. You will likely see the word "git" in red text in the **Git command:** box. This means that Qt Creator cannot find a Git executable. This likely means you will need to install Git.

![image](https://github.com/user-attachments/assets/fb3247b1-c4d9-4119-8ac9-a81b3f3a95a3)

3. Use the following instructions to install Git for your platform:

### Windows

1. Go to [this website](https://git-scm.com/downloads/win) and click "64-bit Git for Windows Setup". This will download the Git for Windows installer.

2. Go through the installer, accepting defaults until you get to the **Choosing the default editor used by Git** screen.

3. Git uses a text editor to perform functions like editing commit messages. This screen may automatically select Vim, but it is not recommended due to being difficult to use. At this point, choose your preferred text editor. Nano, Notepad++ (if installed), or regular Notepad are solid choices.

4. Continue with the installer, accepting defaults.

### Linux

Use your distribution's package manager to install Git. For example, Debian-based distros (including Ubuntu) would use the terminal command `sudo apt install git`.

### Mac

**-- Insert Mac instructions here --**

***

4. Once you have installed and configured Git, you will be presented with the following screen. You must paste the URL of the project Git repository into the **Repository:** box. To get the URL, you can copy [this link](https://github.com/dylondark/cob-taylor-games.git) (right click->"Copy Link") or use the **<> Code** dropdown on the main page of the GitHub repository. Use the **Path:** box to select the path where you would like to save the project folder. **Make sure you remember this location!**

![image](https://github.com/user-attachments/assets/9377bcff-a957-4e7e-b1ec-99a13bb21e7d)

![image](https://github.com/user-attachments/assets/5e3782cf-478c-4a25-a781-88b0ddb1c585)

5. Qt Creator will now clone the repository. Once this has finished, you will be presented with a **Configure Project** screen. If you selected the correct items during install (see [Installing Qt](https://github.com/dylondark/cob-taylor-games/wiki/Installing-Qt)) you should have a compatible kit. Select this kit (if not selected already) and then click **Configure Project**.

![image](https://github.com/user-attachments/assets/2423c2fb-1b2c-4b0c-9cd2-be00ef6a76eb)

6. Qt Creator should now open the project. Click the build button in the bottom left of the window to ensure that you can build the project.

![image](https://github.com/user-attachments/assets/5fdf7e56-bf0c-4577-b22b-2e6ef70a6def)


You can now proceed to [Setting Up Project Filesystem](https://github.com/dylondark/cob-taylor-games/wiki/Setting-Up-Project-Filesystem).