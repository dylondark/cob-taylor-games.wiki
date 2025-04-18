This project has a GitHub Actions workflow set up to automatically build and release a Linux executable the project under certain conditions. This page explains how to use it.

The Actions workflow is set up to automatically build the project in the cloud and then create a release with the executable **whenever you create a git tag starting with `v`**. Examples of valid tag names include `v0.3`, `v1.0`, `vtest01`, `v.test2`, etc. Once the tag is pushed the workflow will begin running and you can check its progress in the [Actions tab](https://github.com/dylondark/cob-taylor-games/actions).

**NOTE:** This will only work for branches that have the workflow file in them (`.github/workflows/autobuild-linux.yml`).

## How To Create And Push A Tag

1. Open a terminal inside of the project repository. You can use the `Terminal` tab at the bottom of the screen in Qt Creator to automatically do this.

![image](https://github.com/user-attachments/assets/2988e0ca-afb4-46bc-90fe-7ed657f0000e)

2. Ensure that the repository is at the commit you want to tag. When creating the tag, it will point to the commit you are currently at. You can check which command you are on by entering `git log --oneline`. Whichever commit in the list HEAD is pointing to is the commit you are on.

3. Enter the command `git tag <name>`, replacing <name> with the name of your tag (starting with `v` of course).

4. Push the tag with `git push origin <name>`, <name> being the name of your tag.

Now you are done! As mentioned previously you should now see an action starting in the Actions tab, and a release will be posted in the [Releases tab](https://github.com/dylondark/cob-taylor-games/releases) after the action has completed.

## How To Delete A Tag And Release

Sometimes you may want to delete a tag and release, like for example in the case of making a test tag to test the automatic build system.

To do this, follow these steps:

1. Go to the [Releases page](https://github.com/dylondark/cob-taylor-games/releases) on the GitHub repository. Find the release that you want (if it exists), and click the trash can delete icon.

2. Head to the [Tags page](https://github.com/dylondark/cob-taylor-games/tags). Find the tag that you want to delete, click the **...** button and then click **Delete tag**.

![image](https://github.com/user-attachments/assets/e5aa2fe0-8811-4257-8175-6a6b5e2d5824)

3. Finally, open a terminal in your project folder on your local machine, ensure you are on the branch where the tag exists, and run `git tag -d <name>`.
