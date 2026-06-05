# **All about the basics and the barbecue of Line: THE LINE ATLAS** #
_(Line v07 Edition)_


When you press enter in line, your message is stored inside a thread file, and then read by the command interpreter.
You see the message on the screen because the message is also sent to the LineDisplay list. 
You can clear the Line Display by typing cls, but you don't actually clear the Line environment or thread itself, every message you have sent is still there.

_To prevent confusion, if I put parentheses around the input to a command, know that they are just there to signify they are inputs, not that parentheses are required to be there. However, when I use quotation marks, assume that they are required to be there._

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

### First Steps

Use **pwd** to see your current directory.

Use **ls** to see the contents of that directory.

Use **cd** to move into another directory.

Use **pfd** to see the contents of the currently focused directory.

***

### Command Syntax

Commands are space-separated.

Examples:

    cd Folder1

    env ent

    func tap resolution

Arguments containing spaces must be enclosed in quotation marks.

***

### Files

    nf (name) (type) (contents)

Creates a file.

    cat (file)

Prints the contents of a file.

    fe rep (file) (contents)

Replaces a file's contents.

    fe app (file) (contents)

Appends contents to a file.

    del (file)

Deletes a file.

***

### Changing Settings

To change the **resolution**, do the following:

    fe rep D:/Main/System/Config/sysresolution 1920x1080

Replace the resolution with anything you want, then:

    func tap resolution

This will push the changes you made to the file into the system, and then the resolution will change accordingly.
You may need to send a few messages or clear the screen in order for all blank space to be filled.
Line will accept any resolution, but not all may be readable.



You can change whatever you want to inside the config folder. To get there quickly, use jump.

    jump cfg

Use the ls command to see all the config files, and cat to see their contents.
You can easily change their contents by using the fe command.
This is how you would change the background color to pink:

    fe rep syscolor FFB6C1

It is important to note that hex codes are only supported in versions v6+, and changing the resolution is only available in versions v7+.

Config files:

* sysColor
> Hex code
* sysFont
> parabolic, curvature, geometric, angular, rexrevamped
* sysFontSize
> 9 by default
* sysresolution
> 480x360 by default
* sysCursor
> Pipe symbol by default (_Matches to the "currentCursor" variable, so to update it, you need to do "func tap syscursor.currentCursor"_)

***


### Functions

Functions are scripts that are used in the internals of the system. These range from variable management to sending text to the terminal to be rendered.
For instance, using a function instead of the command for making a file can have some benefits, such as bypassing certain checks that can cause errors, or placing files in environments. But for the majority of cases, using the command is safer, and can prevent corrupted files from being made.

Here is how you would normally make a file:

    nf file1 txt "Contents in quotes"

Here is how you would do it using functions:

    Func MkFile file1 txt "Contents in quotes" D:/Main/User/Home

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

Use **cd ..** to enter the source of the current directory.

***

### Paths

Paths identify files and directories.

Examples:

D:/Main

D:/Main/System

D:/Main/System/Config

D:/Main/System/Config/sysresolution

Absolute paths begin with D:/.

Many commands accept either:
- an absolute path
- a name in the current directory

***

### SCS & TOGS
SCS = System Control Set
TOGS = Terminal Operations & Global Settings

SCS and TOGS are lists of rules that act like directories in some ways.
These directories are permanent and cannot be deleted. Changing or removing the files in these directories can take away several functionalities in Line. By editing these directories, you can alter the most essential actions that line has. So, don't touch it unless you know what you are doing.
One of the cases you would need to access SCS is to delete the item "AdvancedOn" which essentially enters you into admin. This is a temporary feature and I will implement a more secure method to get administrator privileges once Line has the capability. 

To edit TOGS or SCS, use the DEV command. 

Syntax:

    DEV TOGS Disable "readCmd2"

    DEV SCS Enable "Delete_All" 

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
* Initialize_LDir - This works together with ResetCount to make the initial Line directory and environment. Disabled since v06.
* Initialize_LDefaults - Creates D: directory and all other system directories.
* ResetCount - Resets the count of lines that have been made.
* Del_All_Dirs - Deletes all directories when SCS is run.
* Delete_all - Failsafe, just in case Del_All_Dirs doesnt do its job right.
* AdvancedOn - Disabling/Removing this from SCS gives you extra privileges that you probably shouldn't have.
* WelcMesg - Gives you a nice little welcome message when SCS is run.
* cd1 - Sets many default storage settings and creates many default directories.
* threadedEnvironments - Creates environments upon the _threads_ system.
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
* EraseStorage - Deletes all items in every lane of the storage.
* Version.cset - A .cset file dedicated to keeping track of the current version.
* OldNewLine - Old feature that received input through scratch's question box.
* MkUserFolder - Creates User and Home folders.
* mkSysVars - Makes all variables crucial to system functionality.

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
* NoEnv - If enabled, attempts to run Line without using any environment.

***

### CITRUS / Lime

[Work in progress, project halted]

***

### Environments 

Line Environments are _where_ your messages to the system are recorded and read.
The default Environment is called "LineEnv", and it Inherits all commands and rules that the default system has.
If you were to make your own Environment, you could change what commands the user is able to use inside of your Environment, and what rules the environment follows.

Environments are made using the "nenv" command.

You interact with environments by using the "env" command. You can enter the environment by using "env ent", and leave by either using "env ext" or the Environment's custom leave command.

Environments have **2** crucial files that determine how they act: cmd.tbl, and env.cfg.
The command table (cmd.tbl) is responsible for telling the system what commands exist inside of the environment, whether they exist in the main system or not. 
The Env config serves as the pointer to what scripts certain custom commands run, and what commands are aliased.

***

### Administrator Privileges

Line contains an advanced mode used for development.

The current method of entering advanced mode is by disabling the SCS entry:

AdvancedOn

This method is temporary and may change or be removed in future versions

***

### The Tree

D:/Main

├─ Line

    ├─ LineEnv

    ├─ env.cfg

    └─ cmd.tbl

├─ User

    └─ Home

└─ System

    ├─ Config

    ├─ ManPages

    └─ LinePackages

***

### Major Versions

v07 - Config system and runtime settings

v06 - Paths x6 migration

v05 - Environment system

v04 - Internal Architecture system

v03 - Various system level commands

v02 - Foundation for crucial commands and User Interface

v01 - New command interpreter

v00 - Bare bones functionality and command interpreter


***

### All commands:

* jump (name)
* cls 
* knowall
* pwd
* ral (range)
* cd (directory)
* nd (dirname) (location)
* help
* ls (dirname)
* testDir
* dev (scs/togs) (disable/enable) (set)
* nf (name) (type) (contents)
* cat (file)
* uptime
* status
* rep
* repeat 
* del (item)
* delete (item)
* print (file)
* echo (input)
* lde (type)
> lde accepts "name", "path", or "type" as an input.
* man (cmd)
* manual (cmd)
* tick (cset)
* exe (file)
* execute (file)
* mv (item) (location)
* copy (item) (location)
* env (mode) [args]
* version
* pkg (pkgName)
* nenv (name) (location)
* env (method) [args]
* pwe
* pfd
* fd (dirname)
* func (function) [args]
* fe (filename) (method) (change)