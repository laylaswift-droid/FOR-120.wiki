## **Image Mounting** 
* Disk images cannot be opened like traditional files, hence you can access it either using a forensic tool to analyze its contents or mount the image to view its contents in a file-system view.
* Mounting enables you to view the image a virtual disk drive.
* Mounting is a process in which the operating system makes files and directories on a storage device available to access via the computer’s file system
* Unmounting is the opposite
* Mount-point is the drive letters or disk numbers, takes you to root folder (Windows is strict with mount point vs Linux is much more free in their 
* Usually only in read-only mode to guarantee integrity. Some tools allow writing mode and allow you to make modifications to the image file.
* These modifications may be saved to the original image or to cache file to retain the image integrity

**Why** **do** **we** **need** **mounting?**
* It’s preferable to mount a forensic image file to view and interact with its data using the file system which makes it easier to:
1. Run a third-party application (such as antiviruses)
2. View files via their native applications (browse files using windows explorer the same way the u ser did)
3. Easily copy files from the mounted image to your machine
4. No need to analyze the unallocated space
5. Run parsing scripts and searches from windows or linux

**Image** **Mounting-Self** **Reading**
* The data is stored in your computer in specific, structured file formats. This format is defined by the used file system.
* To interpret the data properly, the computer should not be able to recognize and read this format if the computer does not recognize the format, it will return errors.
* Forcing your computer to work with corrupted  or unrecognizable formats will cause it to write data incorrectly, possibly rendering unrecoverable all the files stored on the media.

### Lab 2.5: Demonstrates different types of images and also different imaging tools
[Lab 2.5](https://docs.google.com/document/d/113FSKN-R-lZdUlxVP-43anrscpWzqGqp/edit?usp=drive_link&ouid=105433708443993343912&rtpof=true&sd=true)
