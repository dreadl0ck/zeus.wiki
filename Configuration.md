The configfile allows customization of the behaviour,
when a ZEUS instance is running in interactive mode this file is being watched and parsed when a WRITE event occurs.

To prevent errors by typos ZEUS will warn you about about unknown config fields.

However, the builtin *config* command is recommended for editing the config,
it features tab completion for all config fields, actions and values.

    Usage:
    config [get <field>]
    config [set <field> <value>]

**Config Options:**

Option                | Type   | Description
--------------------- | ------ | ----------------------------------------------------------------
MakefileOverview      | bool   | print the makefile target overview when starting zeus
AutoFormat            | bool   | enable / disable the auto formatter
FixParseErrors        | bool   | enable / disable fixing parse errors automatically
Colors                | bool   | enable / disable ANSI colors
PassCommandsToShell   | bool   | enable / disable passing unknown commands to the shell
WebInterface          | bool   | enable / disable running the webinterface on startup
Interactive           | bool   | enable / disable interactive mode
Debug                 | bool   | enable / disable debug mode
RecursionDepth        | int    | set the amount of repetitive commands allowed
ProjectNamePrompt     | bool   | print the projects name as prompt for the interactive shell
AllowUntypedArgs      | bool   | allow untyped command arguments
ColorProfile          | string | current color profile
HistoryFile           | bool   | save command history in a file
HistoryLimit          | int    | history entry limit
ExitOnInterrupt       | bool   | exit the interactive shell with an SIGINT (Ctrl-C)
DisableTimestamps     | bool   | disable timestamps when logging
StopOnError           | bool   | stop script execution when theres an error inside a script
DumpScriptOnError     | bool   | dump the currently processed script into a file if an error occurs
DateFormat            | string | set the format string for dates, used by deadline and milestones
TodoFilePath          | string | set the path for your TODO file, default is: "TODO.md"

> NOTE: when modifying the Debug or Colors field, you need to restart zeus in order for the changes to take effect. That's because the Log instance is a global variable, and manipulating it on the fly produces data races.