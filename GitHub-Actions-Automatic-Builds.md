This project has a GitHub Actions workflow set up to automatically build and release a Linux executable the project under certain conditions. This page explains how to use and maintain it.

# How To Use

The Actions workflow is set up to automatically build the project in the cloud and then create a release with the executable **whenever you create a git tag starting with `v`**. Examples of valid tag names include `v0.3`, `v1.0`, `vtest01`, `v.test2`, etc. Once the tag is pushed the workflow will begin running and you can check its progress in the [Actions tab](https://github.com/dylondark/cob-taylor-games/actions).

**NOTE:** This will only work for branches that have the workflow file in them (`.github/workflows/autobuild-linux.yml`).

## How To Create And Push A Tag

1. Open a terminal inside of the project repository. You can use the `Terminal` tab at the bottom of the screen in Qt Creator to automatically do this.

![image](https://github.com/user-attachments/assets/2988e0ca-afb4-46bc-90fe-7ed657f0000e)

2. Ensure that the repository is at the commit you want to tag. When creating the tag, it will point to the commit you are currently at. You can check which command you are on by entering `git log --oneline`. Whichever commit in the list HEAD is pointing to is the commit you are on.

3. Enter the command `git tag <name>`, replacing <name> with the name of your tag (starting with `v` of course).

4. Push the tag with `git push origin <name>`, <name> being the name of your tag.

Now you are done! As mentioned previously you should now see an action starting in the Actions tab, and a release will be posted in the [Releases tab](https://github.com/dylondark/cob-taylor-games/releases) after the action has completed.