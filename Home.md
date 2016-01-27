####$ Set environment variable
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

####$Check system and process status
`top`
