# Capture the Flags 

In this Wiki I'm going to review and resolve some captured the flags from different platforms, some of them are:
+ root-me 
+ hack-the-box
+ Hackme
+ Defcon

These are the topics that I'm going to mention:
- App-script
- Network analysis

## App-script

The first challenge is from the Root-me webpage (_bash - System 1_) that according to its information it has a "very easy" level, let's see the theory behind it. 

Once we are in the SHH terminal we can see three files, 
```
Makefile  ch11  ch11.c
```
with the command `ls -l` we can see their permissions

```
-r--r----- 1 app-script-ch11-cracked app-script-ch11  494 May 19 18:29 Makefile
-r-sr-x--- 1 app-script-ch11-cracked app-script-ch11 7252 May 19 18:34 ch11
-r--r----- 1 app-script-ch11-cracked app-script-ch11  187 May 19 18:34 ch11.c
```
From the last captured we can see that we have a SUID shell Script, let's see its content (it has readable permissions). SUID file is a special file permission for executable files which enables other users to run the file with effective permissions of the file owner (__Linux__).