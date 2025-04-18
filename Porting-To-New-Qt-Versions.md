This page explains the process of updating the project to target a newer Qt 6 version (such as Qt 6.8 to 6.9). This may be desirable sometimes to obtain new features for example. Updating to a new major version of Qt (such as Qt 6 to 7) will likely involve a LOT more work and will probably not be necessary over the lifetime of the project, so that will not be described here.

Also, if you are going to go through the process of updating Qt for the project, **make sure you follow ALL of the steps laid out in this page, IN ORDER**.

# (1) Updating Your Qt Development Environment

**IMPORTANT:** Before proceeding through this section, ensure that **you have no build errors** on your current branch. This is important so that later if the update causes any issues you know that they are only due to the update.

To update the program you must first update the Qt installation on your machine. To do this, open the Qt Maintenance Tool **(Open Qt Creator->Tools->Qt Maintenance Tool->Start Maintenance Tool)**.

![image](https://github.com/user-attachments/assets/e9393844-6f13-4469-96b7-b9f24faa5845)

Log in to your account if asked. Then, select "Add or remove components" when prompted on what you would like to do.

![image](https://github.com/user-attachments/assets/c4af96f6-d319-426b-83cb-df0cc65b8c14)

You will now be shown a list of the Qt versions available for install/removal. Select the version of Qt 6 you would like to install and choose the appropriate libraries described in [Installing Qt](https://github.com/dylondark/cob-taylor-games/wiki/Installing-Qt). The example below is upgrading to 6.9.0 from 6.8.2.

![image](https://github.com/user-attachments/assets/94e18bcb-47ad-41a5-8050-eda49f987843)

**NOTE:** Optionally, you can also remove the older version(s) of Qt here.

Then proceed through the installer.

After the install has completed, restart Qt Creator and reopen the project. You now need to verify that Qt Creator is using the correct Qt version to build the project. To do this, open the **Projects** tab on the side pane. On the left hand side of this screen there should be a section called **Build & Run** with a list of Qt versions. Select the version you just installed (if it isn't already selected).

![image](https://github.com/user-attachments/assets/a745c04e-72f1-4514-ab8a-f17b494f8ceb)

Now click the computer monitor icon in the bottom left and once again click the Qt version that you just installed.

![image](https://github.com/user-attachments/assets/7ebdbb83-fe23-4dd3-88cb-e0ca74c455d7)

Now you can attempt to build the project. 

# (2) Fixing Errors

Changes in the libraries between Qt versions may introduce breakages in the code. For instance, updating to Qt 6.9 caused these errors due to a change in how the constructor works for `QString`:

![image](https://github.com/user-attachments/assets/997631c9-ec25-46af-8e6b-f8dfbdcaa966)

This was fixed by explicitly casting the PieceTypes to a char.

![image](https://github.com/user-attachments/assets/e40c5c86-3074-437a-b66c-17c291793889)

When fixing errors caused by updates, **make sure you do this for all branches!**

# (3) Finalizing the Update

You must now change the Qt version that the automatic build system uses when building the project (for more information on the automatic build system see [GitHub Actions Automatic Builds](https://github.com/dylondark/cob-taylor-games/wiki/GitHub-Actions-Automatic-Builds)). To do this, first ensure you are on the master branch and open up the workflow file at `/.github/workflows/autobuild-linux.yml` (also you can click [here](https://github.com/dylondark/cob-taylor-games/blob/master/.github/workflows/autobuild-linux.yml)). 

![image](https://github.com/user-attachments/assets/f7ead76a-4c7b-4996-a38e-71c4470b8bf4)

Then, edit the `version:` entry in the **Set up Qt environment** section so that it reflects the new version and commit the changes.

![image](https://github.com/user-attachments/assets/252aa938-c3d6-4ddd-9847-03e7b475d738)

Next, create a new release with the updated Qt version. To do this, once again see [GitHub Actions Automatic Builds](https://github.com/dylondark/cob-taylor-games/wiki/GitHub-Actions-Automatic-Builds). Ensure that the build was successful by checking the [Actions tab](https://github.com/dylondark/cob-taylor-games/actions).

Finally, update the README.md file on the master branch to reflect the new Qt version.

![image](https://github.com/user-attachments/assets/de948e9c-d84d-4e44-89bc-3663b598305e)

# (4) Updating Qt On the Kiosk Machine

*Doing this step immediately after the update is optional, but if you don't do it immediately after updating the target version you will need to do it next time there is a "real" feature update for the display.*

Updating Qt on the kiosk follows the same process as described in **(1) Updating Your Qt Development Environment** (you must use Desktop mode on the kiosk, see [General Usage Details](https://github.com/dylondark/cob-taylor-games/wiki/General-Usage-Details)). 

After this, update the program on the kiosk using the instructions in [General Usage Details](https://github.com/dylondark/cob-taylor-games/wiki/General-Usage-Details).
