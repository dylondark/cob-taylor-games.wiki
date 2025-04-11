This page explains the process of updating the project to target a newer Qt 6 version (such as Qt 6.8 to 6.9). This may be desirable sometimes to obtain new features for example. Updating to a new major version of Qt (such as Qt 6 to 7) will likely involve a LOT more work and will probably not be necessary over the lifetime of the project, so that will not be described here.

# Updating Qt Version

To update the program you must first update the Qt installation on your machine. To do this, open the Qt Maintenance Tool **(Open Qt Creator->Tools->Qt Maintenance Tool->Start Maintenance Tool)**.

![image](https://github.com/user-attachments/assets/e9393844-6f13-4469-96b7-b9f24faa5845)

Log in to your account if asked. Then, select "Add or remove components" when prompted on what you would like to do.

![image](https://github.com/user-attachments/assets/c4af96f6-d319-426b-83cb-df0cc65b8c14)

You will now be shown a list of the Qt versions available for install/removal. Select the version of Qt 6 you would like to install and choose the appropriate libraries described in [Installing Qt](https://github.com/dylondark/cob-taylor-games/wiki/Installing-Qt). The example below is upgrading to 6.9.0 from 6.8.2.

![image](https://github.com/user-attachments/assets/94e18bcb-47ad-41a5-8050-eda49f987843)

**NOTE:** Optionally, you can also remove the older version(s) of Qt here.

Then proceed through the installer.
