# **All about the basics and the barbecue of Line: THE LINE ATLAS** #
_(Line v06 Edition)_


When you type into Line, you aren't actually typing into the Line directory. 
Messages you send are stored inside of the Line Environment called “LineEnv”, and they are displayed by moving them into a display list called “LineDisplay”. You can clear the Line Display by typing cls, but you dont actually clear the Line environment itself, every message you have sent is still there.
_To prevent confusion, if I put parentheses around the input to a command, know that they are just there to signify they are inputs, not that they are required to be there. However, when I use quotation marks, assume that they are required to be there._

Here are some basic commands:

* cls: Clears The Environment display.
* knowall: Lists out all the contents of SCS, and TOGS.
* pwd: Prints the current directory.
* pwe: Prints the current environment.
* pfd: Prints the contents of the current focused directory.
* ral: Puts the entire history of Line on screen
* cd: Changes the current directory.
* nd: Creates a new directory
* nf: Creates a new File
* help: Lists all commands
* ls: Lists contents of current directory

***


### Changing Configs

To change the **resolution**, do the following:

> fe rep D:/Main/System/Config/sysresolution 1920x1080

Replace the resolution with anything you want, then:

> func tap resolution

This will push the changes you made to the file into the system, and then the resolution will change accordingly.
You may need to send a few messages or clear the screen in order for all blank space to be filled.


You can change whatever you want to inside the config folder. To get there quickly, use jump.

> jump cfg

Use the ls command to see all the config files, and cat to see their contents.
You can easily change their contents by using the fe command.
This is how you would change the background color to pink:

> fe rep syscolor FFB6C1

It is important to note that hex codes are only supported in versions v6+, and changing the resolution is only available in versions v7+.


***


### Functions

Functions are scripts that are used in the internals of the system. These range from variable management to sending text to the terminal to be rendered.
For instance, using a function instead of the command for making a file can have some benefits, such as bypassing certain checks that can cause errors, or placing files in environments. But for the majority of cases, using the command is safer, and can prevent corrupted files from being made.

Here is how you would normally make a file:

> nf file1 txt "Contents in quotes"

Here is how you would do it using functions:

> Func MkFile file1 txt "Contents in quotes" D:/Main/User/Home

Every function currently in version 7, with parentheses to show arguments:

* tap (path.variable)
* varAct (varName) (method) (change)
* varMake (name) (contents)
* split (item) (max) (splitBy) (Mode)
* add (Message) (environment)
* send (Message)
* clean (item) (target)
* command (Args) (first arg) (special)
* compileDirectory (directory) (mode)
* copy (file) (destination)
* countSplit (item) (at)
> countsplit counts the occurrences of a certain character inside of a given item.
* pickinput
* read () ()
* scs (input)
* append (contents) (file)

***


### DIRECTORIES

To create a Directory, simply type “nd (name)”.


Line has 6 parallel lists where it stores Paths, Sources (parents), Targets (children), Names, types, and contents. 
Here are examples for the paths that are created for directories and files:

D:/Directory1

D:/Directory1/File1 (.txt)

D:/Directory1/File2 (.txt)

D:/Directory1/Directory2

D:/Directory1/Directory2/file1 (.txt)


Filetypes are not directly in the paths.

The three folders created in Main are:

* Line
* User
* System

***

### SCS & TOGS
SCS = System Control Set
TOGS = Terminal Operations & Global Settings

SCS and TOGS are lists of rules that act like directories in some ways.
These directories are permanent and cannot be deleted. Changing or removing the files in these directories can take away several functionalities in Line. By editing these directories, you can alter the most essential actions that line has. So, don't touch it unless you know what you are doing.
One of the cases you would need to access SCS is to delete the item "AdvancedOn" which essentially enters you into admin. This is a temporary feature and I will implement a more secure method to get administrator privileges once Line has the capability. 

To edit TOGS or SCS, use the DEV command. 

Syntax:

| DEV TOGS Disable "readCmd2"

| DEV SCS Enable "Delete_All" 

TOGS: Terminal Operations & Global Settings
Controls global terminal behavior, input/output handling, and runtime interaction rules.
Modifying TOGS may alter how commands are interpreted or displayed.
Incorrect configuration may cause degraded usability or unexpected behavior.

SCS: System Control Set
This is used for all kinds of configurations and startup commands.
SCS controls what happens on the startup, which decides the behavior of the system.
The SCS only needs to be run once in normal use, but in some cases, you may need to run it more than once.
Think of SCS and TOGS as Line's equivalent to “system32”.
The purple text you see during startup is not actually SCS in real-time, it is essentially just a recap of what SCS did. I cant have the logs happen in real time since the directories and display are not fully configured in that time.

If you want to run SCS for a second time after the initial start, delete the following control sets from SCS:

* Del_All_Dirs
* Initialize_LEnv
* ResetCount
* Delete_all
* ClearLIMB

If you restart Line without disabling all four of these control sets, you will DELETE or CORRUPT ALL files and logs you have made!

If you ever wondered _why_ you have the ability to turn off some of the settings that TOGS and SCS includes, it's probably because it was vital at some point of development, Or it's because I wanted to add another fun way to totally mess up line.

Here is a list of every control in the _System Control Set_ and what they do:
* Run_scs - If Line does not detect this command inside of SCS, it wont run all the commands inside of it.
* Initialize_LDir - This works together with ResetCount to make the initial Line directory and environment.
* ResetCount - Resets the count of lines that have been made.
* Del_All_Dirs - Deletes all directories when SCS is run.
* Delete_all - Failsafe, just in case Del_All_Dirs doesnt do its job right.
* AdvancedOn - Disabling/Removing this from SCS gives you extra privileges that you probably shouldn't have.
* WelcMesg - Gives you a nice little welcome message when SCS is run.
* cd1 - Sets many default storage settings and creates many default directories.
* WarnMesgs - Allows SCS to send you handy dandy warns when things are disabled. These messages can get repetitive, so deleting this gets rid of them.
* InitTOGS - Initializes TOGS.
* ClearLIMB - Clears Limb.
* hideAll - Hides all scratch variable viewer windows on startup
* SCS_Progress - Shows what SCS is doing during startup
* Load_Packages - Creates a LinePackages directory in the system folder and fills it with Line's default packages.
* Reset_Limb_Count - Resets the LIMB counter responsible for preventing two LIMBs with the same name.
* Load_Commands - Refreshes the registered commands.
* ResetMsgCount - Resets the count of message files.
* MkSysFolder - Makes a folder called "System" in D:/Main
* KillTandems - Deletes the Tandem queue.
* EraseStorage - Deletes all items in the [STORAGE] list.
* Version.cset - A .cset file dedicated to keeping track of the current version.
* OldNewLine - Old feature that received input through scratch's question box.

TOGS options:

* Any option that starts with "Filetype:" - A register for filetypes that the user is allowed to use. The system itself is not bound to these limitations
* LinePrefix - Inserts certain symbols at the start of system and user messages.
* renderPTE++ - Displays the current environment through the text renderer "PTE++" made by -REX-.
* CleanLS - Uses an alternate version of the ls command to make it visually pleasing. (Deprecated)
* readCmd2 - Uses an updated version of the command interpreter.
* Wrapfactoring2 - Counts the width of text using the average width instead of the maximum width before it is rendered.
* TorchWrapping - Calculates the width of text during rendering, and accounting for it after.
* Max_Command_Length.cset - An optional way to make the entire system obey a fixed textbox length that cannot be overidden.
* DrawLogos - Draws a logo representing the current focused directory.
* DrawBG - Draws over the last frame instead of erasing the screen.
* msgColors - Gives messages that have certain symbols or have certain prefixes their own color.

***

### CITRUS / Lime

[Work in progress, project halted :c]

***

# Environments #

Line Environments are _where_ your messages to the system are recorded and read.
The default Environment is called "LineEnv", and it Inherits all commands and rules that the default system has.
If you were to make your own Environment, you could change what commands the user is able to use inside of your Environment, and what rules the environment follows.

Environments are made using the "nenv" command.

You interact with environments by using the "env" command. You can enter the environment by using "env ent", and leave by either using "env ext" or the Environment's custom leave command.

Environments have **2** crucial files that determine how they act: cmd.tbl, and env.cfg.
The command table (cmd.tbl) is responsible for telling the system what commands exist inside of the environment, whether they exist in the main system or not. And the env config 
