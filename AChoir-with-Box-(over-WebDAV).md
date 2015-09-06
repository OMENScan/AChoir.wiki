Using AChoir with Box
=====================

*IMPORTANT NOTE: Be aware that Box has File Size Limits that make capturing some artifacts impossible (such as a memory dump or $MFT dump). Also note that the network speed, Artifact size, and the specific forensic utility being used can also affect the likely success or failure of gathering artifacts over WebDAV.  For these reasons I am currently recommending that local acquisition using a disk drive is the most reliable method to use AChoir.  Having said that:*

Box supports WebDav. 

This means that the Win32 API calls that AChoir uses to "MAP:" external (network) drives, will also work with Box.  Simply put: AChoir can be RUN FROM and SAVE IT'S ARTIFACTS TO Box.  This is admittedly slower (and less reliable) than running it from a local drive (a lot slower), but has several advantages:

* It can be run over HTTPS
* An AChoir Toolkit can be HOSTED and RUN from a "Cloud" drive
* Artifacts can be saved to a "Cloud" drive

To do this, you can simply use AChoir's built in "MAP:" action:

1. Net Use (or create an AChoir script), to map to the Box root folder - for example: +
* C:\>net use x: https://dav.box.com/dav /user:MyUserName@box.com
2. Once the drive is mapped - Copy the AChoir installer to the X: drive and run it to install the toolkit on the X: (Box) drive under the X:\AChoir folder. For Example:
* C:\>X:
* X:\>Copy C:\Download\AChoir-inst.exe 
* X:\>AChoir-inst.exe
3. Move the "Remoted.ACQ" script from the \Scripts Directory to the AChoir Root Directory.
4. Copy The AChoir.exe and "Remote.ACQ" to a USB or to the local Drive.
5. Modify the Remote.ACQ script to Map and run from the Box AChoir directory.  For Example: +
SAY: Mapping Remote Drive... +
MAP:https://dav.box.com/dav/Achoir +
SAY: +
SAY: 2. Now Switching To Remote Script... +
SAY: +
INI:&Map\Remoted.Acq
6. Run AChoir with your new script: AChoir /ini:Remote.acq


But... That's too Complicated!
==============================

OK... So optionally you could just copy your local install of Achoir to Box, use Net Use to assign a drive letter, Make that drive your current drive, CD to the remote AChoir directory and run AChoir.exe from there.  That works too ;-)
