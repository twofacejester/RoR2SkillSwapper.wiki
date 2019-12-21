# Unsupported Mode
If you _really_ want to experiment with all the skills available in the game, you can enable unsupported mode. **There is no guarantee that the skills will work, or that you will receive support.**

## Enabling
In your RoR2 folder, navigate to **`BepInEx\config`** and edit the **`twoface.skillswapper.cfg`** file setting **`UnsupportedMode`** to true. To disable unsupported mode, change the value back to false.

## Swapping skills
Due to certain skills having the same name, swapping skills is a little different. Skills must be prefixed with the name of the belonging body. E.g. if you want to swap the Rex's utility skill with the Huntress's blink you would enter **`/swap Treebot 2 HuntressBody:Blink`**.

A full list of the available skills can be found by entering `/dump` into the chat window. This will create a **`dump.txt`** file in the root RoR2 folder. Skills that do not have a name (I.E. displayed as **`""`** in the dump file) are not supported.