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

**condition:** What string sections (a$, b$, c$) need to be met for yara to detect the file.

**Additional flags for strings:** 
  * nocase = searches for the string and will hit regardless of case
  * ascii = searches for only ascii text
  * wide = searches for strings that are encoded with two bytes per character

** you can use many different types of strings, including filename, filesize, etc.**
for this class dont use filesize.

