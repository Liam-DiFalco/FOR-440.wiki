### IOC
IOC = Indicator of Compromise

* Specific crieteria that can be used to distinguish whether or not a machine is compromised
  * A registry key
  * Malware characteristics
    * FileName
    * Size
    * Location
    *  Hash
    *  PE Info
  * Process/Service Info
  * DNS QUeries
  * Files Dropped

### Yara - Scanner Rules
* Platofrms = Windows, Linux and MAC
* Extendible via python
* cons
  * Limited to scanning Executables or processes

* Running Yara
  * yara {OPTIONS} RULES_FILE TARGET
  * TARGET can be file, folder or running process

example:


![{6397CAFD-05E6-48C5-A6B8-8360F7E311A3}](https://github.com/user-attachments/assets/8ce63205-cf9d-42eb-beed-12bf84922318)

### How this works:


**Meta:** information about the file like author, description etc

**Strings:** What strings that the rule is looking for, this is anything that the author can think of. 
* If you want to search for a string in a programs memory, write it in hex so it will always be correct regardless if its ascii or unicode, etc.
* Typically done for shellcode
* You can use **?** to cover potentially changing or unknown hexadecimal values, so if an IP address changes from 10.0.0.10 to 10.0.0.20, you can put **??** for the hex representing that address

**condition:** What string sections (a$, b$, c$) need to be met for yara to detect the file.

**Additional flags for strings:** 
  * nocase = searches for the string and will hit regardless of case
  * ascii = searches for only ascii text
  * wide = searches for strings that are encoded with two bytes per character
  * xor = searches for all byte sequences that match any 1-byte key XOR encoded versions of a string.

**you can use many different types of strings, including filename, filesize, etc.**
for this class dont use filesize.

You can also look for headers of files, for example you can do:

![{6672F0B5-39AF-4157-A9FC-E7B12BB966E1}](https://github.com/user-attachments/assets/22812e50-45f2-4ebe-b168-86d80221d322)

The condition uses the phrase "at" with 0 and it will look for files with the "%PDF" string at the start of a file, which indicates that it is a pdf.

**PE CHARACTERISTICS in YARA**

Using yara you can target features of Portable executable, like section names, number of sections, number of libraries, etc. 

See Examples below:

![{DCEA9BCF-8FBA-4B83-A300-9BD920BE20FD}](https://github.com/user-attachments/assets/ae44eb04-daeb-440b-868b-29ca6730a7f7)
* This rule looks for programs that have 4 sections and section 0 says UPX which means its a packed executable

---

![{A501BD51-7750-464F-9D23-5824BCCEF27D}](https://github.com/user-attachments/assets/ff508f16-1ee3-4f40-89d9-b478334b5a78)
* This rule targets specific imports from specific DLLs, like DeleteFileA within kernel32.dll.

---

![{153ED5D4-456A-4C41-9C08-80D9AF085C22}](https://github.com/user-attachments/assets/20673e57-14cf-4957-9ac4-31a80fdbcb96)
* This rule is checking for high entropy, by going to the first byte of the file, then to the end of the file and have it calculate the entropy.
* you can calculate the entropy of a file by replacing 0, filesize, to whatever byte a section starts and whatever byte the section ends. 

---

![{2A556719-2A18-481E-9AD8-15BE15EF45F6}](https://github.com/user-attachments/assets/09830b4b-bb04-41d3-9137-8250ca01838a)
* imphash whatever idk

---

![{94C38EE9-513A-4469-862D-D64E00C77690}](https://github.com/user-attachments/assets/28a3cb94-5371-4d87-857f-2d05054b31f8)
* **DO NOT DO THIS, LOOKING FOR HASH IS WORTHLESS AND RECCOMENDED BY INDUSTRRY PROFESSIONALS TO NOT USE.**
