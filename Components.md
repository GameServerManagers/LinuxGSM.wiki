
Components are individual scripts containing functions that complete specific tasks.

> Components may sometimes be referred to as function files or just functions and not be confused with bash functions. Components have been named as such to avoid confusion.

A command will call upon components to complete the command. Components may also call upon other components when required. As components are deliberately split up as they may be called upon in several commands throughout LinuxGSM.

Components are located in the `functions` directory,
```
lgsm/functions
```
## Component Categories

Components are split into various categories depending upon the type of task is being carried out.
- alert – Sending alert notifications
- check – completes checks before a command runs.
- command – the component that runs the command and calls upon other components as required.
- compress - compressing map files
- core – core components that are required to run LinuxGSM.
- fix – Applies game server specific fixes to allow the game server to run correctly
- info – gathers data from various sources such as the  OS and game server
- install - components related to installation
- mods – handles game server mods
- query – game server query components
- update – handles updating of game servers and LinuxGSM

## Component Order

Components will launch in sequence as they are required. The following components will normally run in this order when a command is executed:
```
core
command
check
fix
```
It is possible to see the order that components run by enabling `./gameserver dev`. Once enabled component order will be saved in `dev-debug-function-order.log`

Example output of `./gameserver stop` 

```
+ core_functions.sh
++ core_legacy.sh
++ core_messages.sh
++ core_dl.sh
++ core_trap.sh
+ core_getopt.sh
+++ command_stop.sh
++++ check.sh
+++++ check_root.sh
+++++ check_tmuxception.sh
+++++ check_permissions.sh
+++++ check_system_dir.sh
+++++ check_logs.sh
+++++ check_deps.sh
++++++ info_distro.sh
+++++ check_config.sh
+++++ check_ip.sh
++++++ info_config.sh
++++++ info_parms.sh
+++++ check_status.sh
++++ info_config.sh
++++ check_status.sh
++++ check_status.sh
++++ check_status.sh
++++ check_status.sh
++++ core_exit.sh
```

# How Componants are Called

In bash to call another bash script the `source` command is used. However in LinuxGSM this is handled by the `core_functions.sh` componant. This is becuase LinuxGSM will automatically download a componant the first time it is used then call the script.

To call a componant simply add the name of the componant file e.g `info_config.sh` and the componant will be called. If a new componant is being added it must be added to the list of componant scripts in `core_functions.sh` like so.

```
info_config.sh(){
functionfile="${FUNCNAME}"
fn_fetch_function
}
```

