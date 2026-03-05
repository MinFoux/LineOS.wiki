# **All about the basics and the barbecue of Line: THE LINE ATLAS** #
_(Line v05 Edition)_


When you type into Line, you aren't actually typing into the Line directory. 
The “Line” text interface you see is just a display, and it just shows you what is inside the Line directory. 
The Line directory cannot have Files written into it the same way you can put files into other directories that you make, in order for it to be able to cleanly display all commands, it simply cannot be the same type of directory others are. Same goes for the SCS and TOGS directories.

* cls: Clears Line
* knowall: Lists out all the contents of {Line}, CSC, and TOGS
* pwd: Tells you the current directory
* ral: Puts the entire history of Line on screen
* cd: relocates you to another directory
* w: gives you the current placement on the Line display
* wd: gives you the current line you are typing on in the {Line} directory
* wdd: Give you the real (adjusted) line you are typing on in the {Line} directory
* nd: Creates a new directory
* nf: Creates a new File
* help: Lists all commands
* cls -deep: Clears the entire {Line} directory
* ls: Lists contents of current directory


***


### DIRECTORIES

To create a Directory, simply type “nd -yourdirectoryname”.


How does Line handle directories?
It has a list called “Directories” where every single one you create is stored. It splits up the directories by name, which the start of each one is represented by curly brackets {directoryname} and the end is represented by _END:{directoryname}.

Nested directories look like this:

{Directory1}
File1
File2
{Directory1}:{Directory2}
File1
_END:{Directory1}:{Directory2}
_END:{Directory1}

***

### SCS & TOGS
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

Think of SCS and TOGS as Line's system 32.

If you want to run SCS for a second time after the initial start, delete the following control sets from SCS:

* Del_All_Dirs
* Initialize_LEnv
* ResetCount
* Delete_all
* ClearLIMB

If you restart Line without disabling all four of these control sets, you will DELETE or CORRUPT ALL files and logs you have made!

If you ever wondered _why_ you have the ability to turn off some of the settings that TOGS and SCS includes, it's probably because it was vital at some point of development. Or, it's because I wanted to add another fun way to totally mess up line.

Here is a list of every control in the control set and what they do:
* Run_scs - If Line does not detect this command inside of SCS, it wont run all the commands inside of it.
* Initialize_LDir - This works together with ResetCount to make the initial {Line} directory.
* ResetCount - Resets the count of lines that have been made.
* Del_All_Dirs - Deletes all directories when SCS is run.
* Delete_all - Failsafe, just in case Del_All_Dirs doesnt do its job right.
* AdvancedOn - Disabling/Removing this from SCS gives you extra privileges that you probably shouldn't have.
* WelcMesg - Gives you a nice little welcome message when SCS is run.
* cd1 - Sets the current directory to {Line}
* WarnMesgs - Allows SCS to send you handy dandy warns when things are disabled. These messages can get repetitive, so deleting this gets rid of them.
* InitTOGS - Initializes TOGS.
* ClearLIMB - Clears Limb.
* hideAll - Hides all scratch variable viewer windows on startup
* SCS_Progress - Shows what SCS is doing during startup
* Load_Packages - Creates a {packages} directory and fills it with Line's default packages.
* Reset_Limb_Count - Resets the LIMB counter responsible for preventing two LIMBs with the same name, it is not crucial, but just an option.
* Load_Commands - Refreshes the registered commands.

***

### Lime

Lime is the scripting language that users can write inside of the Line terminal.
You are “using Lime” only when working with .lime or .citrus files. Creating, editing, or executing them. 
Lime is responsible for script logic, adding items to the terminal, and variable management, in addition to executing commands on the user's behalf.

Although Lime _can_ print text files, when you, the user, print a text file using a command, it's not "Lime". When you create a lime script that prints a text file, THAT is Lime.

Lime is strictly involved in the creation and execution of .lime scripts.

***

# Environments #

Line Environments are _where_ your messages to the system are recorded and read.
The default Environment is called "LineEnv", and it Inherits all commands and rules that the default system has.
If you were to make your own Environment, you could change what commands the user is able to use inside of your Environment, and what rules the environment follows.

Environments are made using the "nenv" command, and they cannot be surrounded in curly brackets like directories are required to be.

You interact with environments by using the "env" command with different flags. You can enter the environment by using "env -ent", and leave by either using "env -ext" or the Environment's custom leave command.

Environments have **2** crucial files that determine how they act: cmd.tbl, and env.cfg.
The command table cmd.tbl is responsible for telling the system what commands exist inside of the environment, whether they exist in the main system or not.


***

<img width="207" height="109" alt="image" src="https://github.com/user-attachments/assets/eac12bbf-0ad3-4312-a1cd-ff0c05c9f258" />

Extended uptime can decrease fps.