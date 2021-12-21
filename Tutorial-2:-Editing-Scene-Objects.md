![what files will normally be in there](https://media.discordapp.net/attachments/798431569911087124/922692862850781184/what_the_files_would_normally_be_in_there.png)
as you see here, these files are in the folder, lets now open and edit these files;
(IMPORTANT: Close the game engine before editing files since it may bug the engine. Not 100% sure)

Use any editor of your choice, i recommend Notepad++, Sublime text or even just the Original Notepad that comes with your OS.

Right Click on the 'projectGUI.OPG14' file and open the file with the app you want and then you will see this;
(NOTE: if you get an error message, its a bug i found and im trying to fix.)
If get an error, just go back to the folder and make new files one which are;

projectGUI.OPG14
Game_Scripts.s14c

(Remeber that the file extensions ARE NEEDED)
Now you got the file opened, remove everything!, its not needed for now..
then type this

`Create.Panel(25, 330, 825, 64, White,panel1)` in the file

Now lets break the syntax down;

The first 2 numbers are the X and Y Pos these 2 numbers just tell the position of the Object
The Next 2 tell the engine the X and Y Size of the Object.
After that is the Color of the Object, You Can Set it Red, Green, Blue, White, Black for now..
the last value is Name of the object in the Scene.

After that, Reopen the project, it should show up!, if it did Congrats!! You made your First Object!.

This is the end of the tutorial for now