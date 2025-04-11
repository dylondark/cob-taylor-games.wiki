This page explains the process of updating the project to target a newer Qt 6 version (such as Qt 6.8 to 6.9). This may be desirable sometimes to obtain new features for example. Updating to a new major version of Qt (such as Qt 6 to 7) will likely involve a LOT more work and will probably not be necessary over the lifetime of the project, so that will not be described here.

# Updating Qt Version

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

# Fixing Errors

Changes in the libraries between Qt versions may introduce breakages in the code. 