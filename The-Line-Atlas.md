###**All about the basics and barbecue of Line.**
BASICS

When you type into Line, you aren't actually typing into the Line directory. 
The “Line” text interface you see is just a display, and it just shows you what is inside the Line directory. 
The Line directory cannot have Files written into it the same way you can put files into other directories that you make, in order for it to be able to cleanly display all commands, it simply cannot be the same type of directory others are. Same goes for the SCS and TOGS directories.

* Cls: Clears Line
* Knowall: Lists out all the contents of {Line}, CSC, and TOGS
* Pwd: Tells you the current directory
* Ral: Puts the entire history of Line on screen
* Cd: relocates you to another directory
* W: gives you the current placement on the Line display
* Wd: gives you the current line you are typing on in the {Line} directory
* Wdd: Give you the real (adjusted) line you are typing on in the {Line} directory
* Nd: Creates a new directory
* Nf: Creates a new File
* Help: Lists all commands
* Cls_deep: Clears the entire {Line} directory


DIRECTORIES

To create a Directory, simply type “nd -yourdirectoryname”.
If you are in AdvancedOn mode, you have the option to make the directory Un-Eraseable by adding “-ue” before your directory name. It should look like: “nd -ue -yourdirectoryname”

How does Line handle directories?
It has a simple list called “Directories” where every single one you create is stored. It splits up the directories by name, which the start of each one is represented by curly brackets {directoryname} and nesting is represented by more curly brackets. {{directoryname2}}
If there is a directory {} and then it is followed by a directory with double curlies {{}} then, that tells Line that the one with the more brackets is inside the other.

{Directory1}
File1
File2
{{DirectoryToo}}
File1
{Directory2}

When a program wants to reference/access a nested directory, it looks like: {Directory1}:{{DirectoryToo}}, so that you can have two nested directories that have the exact same name, because they are in different directories, it just works. 
SCS & TOGS
SCS = System Control Set
TOGS = Terminal Operations & Global Settings

These directories are permanent and cannot be deleted. Changing what files are in these directories can take away all functionality in Line. You can change the very way Line works by changing what’s in these directories. So, don't touch. And since messing with SCS is the only way to get into AdvancedOn mode, I guess that is the ONLY reason to change things there, you have my permission to do that and nothing else, LOL.

TOGS: Terminal Operations & Global Settings
Controls global terminal behavior, input/output handling, and runtime interaction rules.
Modifying TOGS may alter how commands are interpreted or displayed.
Incorrect configuration may cause degraded usability or unexpected behavior.

SCS: System Control Set
This is used for all kinds of configs and startup commands.
Controls what happens on the startup, and several important tasks during runtime.
The SCS only needs to be run once in normal use, but if you are a developer, you may need to run it more than once.

If you want to run SCS for a second time after the initial start, delete the following control sets from the SCS directory:

* Del_All_Dirs
* Initialize_LDir
* ResetCount
* Delete_all

If you restart Line without disabling all four of these control sets, you will DELETE or CORRUPT ALL files and logs you have made!

CMDLIST

If you feel like Line isn't customizable enough, you can program your own scripts and register them by simply putting your script along with it’s name into the main “Read [ON] [LINE]” block, and adding the name of your command into the CMDLIST. There is no way to delete or customize the CMDLIST through the Line terminal.

THE (In development) FUN PART

If you want to make your own script/program/function/whatever i decide to call it…

First, create your own directory.
nd -example_test

Now you make your script file. 
First, you tell it what it’s name is, what file type it is, and then where it is being created.
nf -example_scrimpt -script -{example_test}

Then you can edit it by using the File Edit command


fe -{example_test} -example_scrimpt


This tells the command where the file is, and what file you want to edit there.
Since this file is a script, you can change the script type.

fe -{example_test} -example_scrimpt -print

Here I have set the script type to a “print” script.

fe -{example_test} -example_scrimpt -print -Hello World

Now, this script is set to print “Hello World” into the terminal.
We can execute it by typing:

exe -{example_test} -example_scrimpt

Boom! Ye olde script.
