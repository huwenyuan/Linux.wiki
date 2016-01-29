####$ Set Environment Variable
* **For single user:**

  `vi ~/.bash_profile`

Add:

  `export JAVA_HOME=/usr/lib...`

* **For all users:**

  `vi /etc/profile`

To make it effect:

  `source /etc/profile`

####$ Install OpenJDK on Ubuntu
  `sudo apt-get install default-jre`

  `sudo apt-get install default-jdk`

Or:

  `sudo apt-get install openjdk-7-jre`

  `sudo apt-get install openjdk-7-jdk`

####$Add username in sudoers file
If the user name not in sudoers file, when running `sudo command` will get error:

  `username is not in the sudoers file. This incident will be reported.`

To add username in sudoers file, open `/etc/sudoers`, add following line:

  `username       ALL=(ALL:ALL) ALL`

####$Check System and Process Status
  `top`

####$Check Disk Space
  `df`

The “df” command displays the information of device name, total blocks, total disk space, used disk space, available disk space and mount points on a file system.

  `df -h`  human readable format

####$Check Disk Usage by file/folder
  `du -hs /usr/cad/*`

`-h` means human readable format, `-s` means summarize (for folder, show the total disk usage of that folder)
