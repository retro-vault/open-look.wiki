# Overview

Open Look can run processes when it starts. This allows the user to start background processes they may want to run, such as a screensaver. 

# Start-up script

Open Look executes the `.openwin-init` script in the user's home directory

```
$ ls -ltra .openwin-init
-rw-rw-r-- 1 user1 user1 284 Nov  2 14:25 .openwin-init
$ 
```

The script does not need to be marked as executable for it to be executed.

The following shows an example script, that starts xscreensaver.

```
cat .openwin-init
#!/bin/sh

/usr/bin/xscreensaver &
```
