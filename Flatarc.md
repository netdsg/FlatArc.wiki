**Under Construction!**

# FlatArc Usage Concepts
* Authorization Classes
* Backup Jobs
## Authorization Classes
Authorization classes are sets of credentials that will be used by FlatArc to log into devices and gather configurations or scp files/directories.

Near the top of flatarc.py & flatarcManage.py there is a variable called EVar.

`EVar = 'thisvariablehashesthepasswords'`

Change this EVar variable before creating authorization classes.  This variable is the hash for the passwords and keys that will be encrypted and written to disk and **must the same in both flatarc.py and flatarcManage.py**.
 
Use flatarcManage.py to create Authorization Classes. It's recommended to create authorization classes before creating the backup jobs.  Things to keep in mind:
* Backup jobs only use ssh/scp
* There are two modes (password or key)
* If password is chosen you'll be prompted for a the password
* If Key is chosen the user will be prompted for the private ssh key
* The secrets are encrypted and written to disk in the /usr/local/flatarc/auth_class directory.

When creating Authentication classes the following attributes are required:

* Authentication Class Name - Locally significant name that FlatArc will use to manage this class
* Username - The username used to log into the subject device
* Method (password/key) - The method of authentication to be used by the subject device.
* Secret (password/key) - The actual password or private key necessary to log into the subject device.
# Backup Jobs
Backup Jobs are sets of attributes that enable flatarc to access the configurations or files/directories that will be backed up.  The following attributes are required:
* Job Name - Locally significant name that FlatArc will use to manage this backup job
* Device Status (up/down) - If the status is up backups will be attempted; if down backups will not be attempted.
* Backup Interval - numeric value in hours
* Access Protocol (ssh/scp)
* Backup Directory - This is the name of the directory that will be created to hold this jobs resulting files.  The directory will be found in /usr/local/flatarc/backups
* IP Address - The IP address or resolvable hostname of the subject device.
* Syntax - (vyos/junos/cisco/scp)