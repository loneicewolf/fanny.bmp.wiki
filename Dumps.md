# Fanny Dumps
(more coming soon)

Files:  **fanny.bmp, (lnk files), dll files**

(currently) Contains:

* Dumps of the **files**
* Strings (of the  **files**) 
    - Categorized by both: Topic(E.g Registry) and File/Action (E.g extension of files known in the binary, file-creations, Actions can be  file attribute-setting, or getting Volume Information, (...))
* POCS
* Re-Created: (This one I get many questions of) It's basically, a very simple human-readable  re-creation of some parts of the malware. E.g the malware is setting the file attributes +SH on both itself, some dll files (like mscorwin.dll), and the lnk files (which, are then copied into places like the WINDOWS directory). 

 - A example of a Re-Creation of this is a simple Command Prompt command:

##### To Set the attributes (SYSTEM | HIDDEN) it:
cmd: `attrib.exe +s +h fanny.bmp`

##### similarly, to reverse it:

cmd: `attrib.exe -s -h fanny.bmp`





