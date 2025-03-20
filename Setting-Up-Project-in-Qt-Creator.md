After the Qt setup has finished, you should now have Qt Creator installed. Qt Creator is Qt's official IDE, and the recommended IDE for this project. This page shows how to configure Qt Creator for developing this program.

# Importing Project

1. Open Qt Creator. On first boot, you should be taken to the home screen. On the screen there should be a button that says **Create Project**. Click this.

![image](https://github.com/user-attachments/assets/ca45fcfe-65d3-4277-8833-c0b59db5fab2)

2. This will open a window for creating a project. Click **Import Project** in the leftmost box and **Git Clone** in the middle box, then proceed to the next screen. At this point, you will be asked to set up Git if you have not already.

![image](https://github.com/user-attachments/assets/2babb6e1-66ba-4ca2-a3f8-9f214a123aef)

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