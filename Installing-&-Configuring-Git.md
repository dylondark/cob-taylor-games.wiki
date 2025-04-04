In order to work on this project, you must have Git installed on your machine configured with push access to this repository.

# Installing Git

## Windows

1. Go to [this website](https://git-scm.com/downloads/win) and click "64-bit Git for Windows Setup". This will download the Git for Windows installer.

2. Go through the installer, accepting defaults until you get to the **Choosing the default editor used by Git** screen.

3. Git uses a text editor to perform functions like editing commit messages. This screen may automatically select Vim, but it is not recommended due to being difficult to use. At this point, choose your preferred text editor. Nano, Notepad++ (if installed), or regular Notepad are solid choices.

4. Continue with the installer, accepting defaults.

## Linux

Use your distribution's package manager to install Git. For example, Debian-based distros (including Ubuntu) would use the terminal command `sudo apt install git`.

## Mac

### Installing Homebrew
In order to install git, you need to have Homebrew installed on your machine, below are the instructions for Homebrew installation followed by git.

Open your terminal and type the following commands for Homebrew installation

1. `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Once you are done you'll see few commands which are generated in your terminal such as below:
<img width="670" alt="image" src="https://github.com/user-attachments/assets/4057f712-ffbd-400f-840b-b6f6ed33b89d" />

**Note: the below are just an EXAMPLES but not actual commands, check your terminal for exact commands, paste each of the command individually and run them**

2. `echo >> /Users/neeleshkatukojwala/.zprofile`

3. `echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/neeleshkatukojwala/.zprofile`

4. `eval "$(/opt/homebrew/bin/brew shellenv)"`

Once you are done check Homebrew installation with the following command

5. `brew` 

It should show up something like this:

<img width="374" alt="image" src="https://github.com/user-attachments/assets/bdd89570-5a67-439b-b2ef-d5a66db02a1f" />


### Installation of git
6. `brew install git`

You should see this when you are done with git installation.

<img width="469" alt="image" src="https://github.com/user-attachments/assets/ceefca6d-9d21-438f-8f10-8f2cce170579" />


# Obtaining Push Access

Git requires authentication with your GitHub account to allow you to push code to this repository. How to do this will vary by platform, but beforehand check that you are invited as a collaborator to this repository.

## Windows

Windows setup is simple. When you attempt to push, Windows will pop up a message asking you to sign in to GitHub. Once you sign in via the browser and return to Qt Creator, you should now be able to push.

## Linux/Mac

1. Install `gh`, the GitHub command-line interface through your package manager. On Linux, this is your distro's package manager (`sudo apt install gh` for Debian and Ubuntu distros), on Mac this is Homebrew (`brew install gh`)

2. Run the command `gh auth login`.

3. It will ask you where you use GitHub. Choose `GitHub.com`.

4. It will then ask you for your preferred protocol for Git operations. Choose `HTTPS`.

5. Finally, it will ask you for how you would like to authenticate. Choose `Login with a web browser`.

6. Copy the provided code and use it to log in to GitHub in your browser. 

![image](https://github.com/user-attachments/assets/6faec6dd-9928-4f8a-b875-0a13f875c12e)

After you complete this, Git should now be authenticated with GitHub and you should now be able to push to the repository.