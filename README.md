# Little-Writer-Desktop-Companion-Demo-Linux-compatibility-workaround

This tool has only been tested for Linux Mint  
Redirects your inputs to the Little Writer Desktop Companion, there are more issues with the Linux version that has not been fixed. (When playing, make sure you click above the button you want to click due to an offset error.)

If you encounter an error, look at the bottom for error handling.


# !!! Warning !!!

**I don't actually know much about programming, this is my first ever project being put out to the world.**  
**When you close the project it won't fully close. It will only stop sending commands to desktop companion.**  
**The only way to fully close it is to restart your computer, meaning that repeatedly opening and closing this will slowly eat up performance.**  
**This shouldn't be a problem if you regularly turn on and off your computer. But if you leave your computer on for months on end without turning it off once, I don't know what will happen.**


Requirements:  
Linux distribution.  
Access to command panel with sudo privileges.  
An internet connection.  

You'll need to install the following:
1. Python3
2. pynput
3. Tinker
4. xdotool  

To do this:

1. Open command panel.
Navigate to the bottom left menu, and search cmd to bring one up in the search results.

2. run 'python3 -V' in cmd
If it returns with a version number, skip step 3.

3. If you don't have python, run 'apt install python3' in cmd

# !!! Warning !!!
**I have since learned that you're apparently not supposed to use 'apt install' for Python dependencies. Since you're giving root access to a program you're installing, which is not the greatest idea for security reasons. You're supposed to use the pip installer, which I don't know how to do. So I recommend you research that some other place. Sorry.**
**You'll need to install the following:
pynput
tkinter**
**You'll still need to use: "apt-get install xdotool" It's different since it's not a Python dependency. I'll leave the old instructions up in case you don't care about the risk, just don't say I didn't warn you**

4. run 'apt install python3-pynput' when it asks for permission, type 'y' and then hit Enter.  
(If the command panel states that 'python3-pynput is already the newest version then you've already done this step and can move on. The same thing applies to any time you use 'apt install' during this guide.)

5. run 'apt install python3-tk' when it asks for permission, type 'y' and then hit Enter.

6. run 'apt-get install xdotool' when it asks for permission, type 'y' and then hit Enter.  
Note that the lack of 'python3-' in the command, that is on purpose. This is a Linux dependency rather than a Python one, if you're using pip you'll have to run this command as is without converting it to pip.






# Starting

1. Click on 'lwdc_linux_compatibility_workaround.zip' from GitHub(That's this page you're on right now, you'll have to scroll up.)

2. Go to the three dots in the top right corner and click download.

3. Unzip the program and move it to whatever location you like.

4. Try double clicking Program.py
If the file opens as a text editor, it does not have permissions. Go to the adding permissions part of the Errors.

5. Click run or 'Run in terminal.'

# Errors

## Installing dependency is not working.
If you don't have the proper permissions, you won't be allowed to install anything.  
Try adding sudo to the start of your command.  
By default it should ask for your sudo password.(Your sudo password should be the same as your login password, by default.)



## Adding permissions
1. Right click on Program.py 
2. Click on Properties.
3. Go to Permissions.
4. Make sure the 'Allow running file as executable.' is checked.
Repeat this process for Type.sh

Disclaimer
I vibecoded some of this, not proud of it, but I really didn't know what to do, and at the time I wasn't planning to publicly release it.
