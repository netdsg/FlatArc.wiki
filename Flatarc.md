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