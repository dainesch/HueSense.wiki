# Welcome to the HueSense wiki!

## FAQ

**How can I reset the database?**

On Windows open Windows Explorer and go to you home directory (%USERHOME%). Delete the subdirectory ".huesense".

**How can I reset the configuration?**

Open the startmenu and type "regedit". Go to the location "Computer\HKEY_CURRENT_USER\Software\JavaSoft\Prefs\lu\dainesch\huesense" and delete the keys "bridge" and "bridge/Key".

**How do I configure the bridge manually?**

Create a new text file and paste the following into it:
```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\JavaSoft\Prefs\lu\dainesch\huesense]
"bridge"="192.168.178.xx"
"bridge/Key"="INSERT KEY HERE"
```
Edit the bridge IP and KEY then save the text file with an **.reg** extension. The doubleclick on the created .reg file.
