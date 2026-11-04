## **Image Formats**

Compare image formats: Raw images (dd), EnCase (E01), FTK SMART, and the Advanced Forensic Format (AFF).

### Most common formats:
1. Raw Images (dd)
*   Bit-by-bit copy from evidence source
*   Exact same size as source evidence (even if the drive contains little data-so even empty space). Exception is ‘targeted image’ 
*   Contains no additional metadata information about the image file itself (no name, size, timestamps, and other information in the image’s own inode)
2. EnCase EWF (E01)
* Proprietary format from EnCase
* Supports many features (metadata, compression, encryption, hashing, and split files)
* Forensic file formats are sometimes called evidence containers
* Metadata details: hashes, drive geometry (bytes/sectors, sector count), timestamps, case information, etc. (slide 6 from Image Formats & Evidence Acquisition slideshow)
3. FTK SMART
* Also, proprietary format from AccessData
* Supports many features: metadata, compression, encryption, hashing, and split files
4. The Advanced Forensic Format (AFF)
* Includes all the same things as forensic format PLUS additional encryption
* Open-source! An extensible file format for storing disk images and associated metadata.

_slack_ _space:_ _space_ _that_ _cannot_ _be_ _used_ 

### Missing from desired forensic features:
* Cryptographic hashing
* Improved error handling
* Logging
* Performance enhancements (compression)
* Verification checking
* Progress monitoring (may take hours!)


How to view metadata details in FTK Imager
1. File > Add Evidence, and change bottom side panel to Properties

**Lab** **2.1**
1. Attach VHDs from Lab 1
2. Take raw image of evidence 1 two times in a row.
3. Take E01 image of evidence Fat32 two times in a row.
4. Compare hashes with HashMyFiles
[Completed lab](https://docs.google.com/document/d/1WlsrcKHSScpOvXBJ0TbsT5cWfetOgb9c/edit?usp=sharing&ouid=105433708443993343912&rtpof=true&sd=true)

## **Digital** **Evidence** **Acquisition**
Acquiring images in different formats. See notes: [Notes](https://docs.google.com/document/d/10a2M_U0f3gXX2b487UchPLs9mghXGttzOTAYJssCSqI/edit?usp=drive_link)

**Lab** **2.2**
1. Attach VHDs from Lab 1
2. Create a physical image of evidence #2 VHD
3. Create a logical image of evidence #1 VHD
4. Add both images to FTK Imager
5. Compare images in a variety of ways
[Completed lab](https://docs.google.com/document/d/1ZUBiUJdU14oR6dH8yiGbV2YUQZp5C_C-/edit?usp=drive_link&ouid=105433708443993343912&rtpof=true&sd=true)


