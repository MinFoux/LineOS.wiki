# Tandems / Runtime #

Tandem is a runtime system that is constantly running parallel to the user's inputs and the systems feedback to those inputs.
Tandem only runs when there is a Tandem TO run. 
The Tandem list has a list of Tandems that have a specific set of instructions, as well as how many times the Tandem wants to be run.
The user can write a Tandem that can loop once, or a Tandem that loops indefinitely.

Tandems can run commands in a separate environment to the environment that the user is in, effectively making it invisible. This also allows users to modify their Tandem environment to only give them specific permissions.

Tandems are kept in a queue, the system is constantly iterating over the queue to see if there is a Tandem that wants to be run. 
Every time a Tandem is run, it's loop count is decreased by 1. When it reaches 0, it is removed from the queue.


# Development Version Naming Scheme #

Template: 
> vXX-0X

I have 6 stages of development:

01 = At least one new change/feature in two or more sections of the changelog.

02 = 1 or more new changes/features in all areas of changelog.

03 = 75% of planned features started.

04 = All planned features started, but not finished.

05 = All planned features almost complete if not already completed.

06 = All planned features and other features fully developed.


# Random stuff #

If you are in AdvancedOn mode, you have the option to make the directory Un-Eraseable by adding “-ue” before your directory name. It should look like: “nd -ue -yourdirectoryname”

Lime-powered text styling: the print command in line should be able to change the highlight color, text color, text size, text position, and more!

