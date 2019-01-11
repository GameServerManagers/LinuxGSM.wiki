
Components are individual scripts containing functions that complete specific tasks.

> Components may somtimes be refered to as function files or just functions and not be be confused with functions. Components has been names as such to avoid confusion.

A command will call upon components to complete the command. Components may also call upon other components when required. As components are delibratly split up as they may be called upon in several commands thoughtout LinuxGSM.

Components are located in the `functions` directory,
```
lgsm/functions
```
## Component Categories

Components are split into various categories depending upon the type
   of task that is being carrying out.
- alert – Sending alert notifications
- check – completes checks before a command runs.
- command – the component that runs the command and calls upon other components as required.
- compress - compressing map files
- core – core components that are required to run LinuxGSM.
- fix – Applies game server specific fixes to allow the game server to run correctly
- info – gathers data from various sources such as the  OS and game server
- install - componants related to installation
- mods – handles game server mods
- query – game server query components
- update – handles updating of game servers and LinuxGSM

## Component Order

Components will launch in sequence as they are required. The following components will normaly run in this order when a command it executed:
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