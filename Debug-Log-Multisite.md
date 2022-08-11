# Debug Log Multisite

If running WordPress Multisite, with the debug mode enabled, one debug.log file is used for errors logged from each network website. With this tweak, each website in the network will have own log file that has website ID in the file name.

## How this plugin works

This is a simple plugin, that changes debug log file with the help of `ini_set` function, only for the multisite installations.
