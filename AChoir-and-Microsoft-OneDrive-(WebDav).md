Using AChoir with Microsoft OneDrive
====================================

*IMPORTANT NOTE: Be aware that OneDrive has File Size Limits that make capturing some artifacts impossible (such as a large memory dump). Also note that the network speed, Artifact size, and the specific forensic utility being used can also affect the likely success or failure of gathering artifacts over WebDAV.  For these reasons I am currently recommending that local acquisition using a disk drive is the most reliable method to use AChoir.  Having said that:*

Microsoft's OneDrive supports WebDav.  

This means that the Win32 API calls that AChoir uses to "MAP:" external (network) drives, will also work with OneDrive.  Simply put: AChoir can be RUN FROM and SAVE IT'S ARTIFACTS TO Microsoft OneDrive.  This is admittedly slow (VERY slow), and less reliable - but has some advantages:

* It can be run over HTTPS
* An AChoir Toolkit can be HOSTED and RUN from a "Cloud" drive
* Artifacts can be saved to a "Cloud" drive

To do this, you can simply use AChoir's built in "MAP:" action:

1. Find out what your OneDrive Customer ID is by logging in to OneDrive and looking at the "&cid=" in the URL. For example: +
https://onedrive.live.com/?id=xxxxxxxxxx&cid=yyyyyyyyyy&group=0 +
In this case, the Customer ID is "yyyyyyyyyy"
2. Net Use (or create an AChoir script), to map to the OneDrive root folder - for example: +
* C:\>net use x: https://d.docs.live.net/yyyyyyyyyy /user:MyUserName@msn.com
3. Once the drive is mapped - Copy the AChoir installer to the X: drive and run it to install the toolkit on the X: (OneDrive) drive under the X:\AChoir folder. For Example:
* C:\>X:
* X:\>Copy C:\Download\AChoir-inst.exe 
* X:\>AChoir-inst.exe
4. Move the "Remoted.ACQ" script from the \Scripts Directory to the AChoir Root Directory.
5. Copy The AChoir.exe and "Remote.ACQ" to a USB or to the local Drive.
6. Modify the Remote.ACQ script to Map and run from the OneDrive AChoir directory.  For Example: +
SAY: Mapping Remote Drive... +
MAP:https://d.docs.live.net/yyyyyyyyyy/Achoir +
SAY: +
SAY: 2. Now Switching To Remote Script... +
SAY: +
INI:&Map\Remoted.Acq
7. Run AChoir with your new script: AChoir /ini:Remote.acq


But... That's too Complicated!
==============================

OK... So optionally you could just copy your local install of Achoir to OneDrive, use Net Use to assign a drive letter, Make that drive your current drive, CD to the remote AChoir directory and run AChoir.exe from there.  That works too ;-)
