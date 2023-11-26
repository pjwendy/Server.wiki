Welcome to the Server wiki!

# Working notes:
* 23/10/29
  * Following guide found here: https://docs.eqemu.io/server/installation/ground-up-windows-install/
  * Deleted old fork
  * Re-created fork from EQServer/Server : https://github.com/EQEmu/Server
  * Compiled

* 23/10/30
  * Ran cmake-gui to generate solution again with bot code enabled
  * https://cmake.org/cmake/help/latest/guide/user-interaction/index.html#cmake-gui-tool
  * Documentation on Wiki is out of step with what is shown in the cmake menu
  * Compiled, output in .../build
  * Looking at the code I see that we have logging for both ClientServer and ServerClient. Thinking that for a first iteration I should enable logging to file and write something that can then query the logs in realtime (something like tail) and then export the events to RabbitMQ. This doesnt require any code change and for this initial investigation of the protocol should be enough
    * https://docs.eqemu.io/server/logging-system/logging-categories/
    * https://docs.eqemu.io/server/logging-system/logging-system/
    * https://github.com/EQEmu/Server/blob/master/common/eqemu_logsys_log_aliases.h (83,84,85)
  * Logging is handled by a central logging system which today supports file, console, gmsay and discord. Should be possible to add rabbitMq here

* 23/11/26
  * Installed Ubuntu 22 on 2x NUCs