**Qt runs on Windows, Mac, and Linux. Therefore you can use any for development (although Linux will be the most accurate, see Target System Information).**

1. To install Qt, go to [this link](https://www.qt.io/download-qt-installer-oss) and download the Qt Online Installer for your platform.
2. The installer will require you to sign in with a Qt account.
3. Check **I have read and agree to the terms and conditions of using Open Source Qt** and **I'm an individual and do not use Qt for any company**.
4. When the installer gets to the screen where it asks you for the installation folder, specify the folder where you want Qt to be installed (or accept the default which is usually your home folder), and then highlight **Custom Installation** and click next.
5. Check the following boxes for whatever the newest stable (non-beta) version of Qt 6 is for you. In this example it is 6.8.2.

**NOTE:** On Windows make sure to select the **MinGW** compiler option (NOT LLVM-MinGW). There will be no choice of compiler on Linux, just check **Desktop**.

![image](https://github.com/user-attachments/assets/41411150-5544-4a07-ad18-e9c9c887ed21)

6. Then continue through the installer, accepting all agreements.

Once the install has finished, you can proceed to [Setting Up Project in Qt Creator](https://github.com/dylondark/cob-taylor-games/wiki/Setting-Up-Project-in-Qt-Creator).