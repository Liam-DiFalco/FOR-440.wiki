### BUFFER OVERFLOW
a **BUFFER OVERFLOW** takes advantage of overflowing the memory of a service by padding an area with garbage hex so they can drop there payload

* Below is a simple snort rule to detect a simple BOF attack, you can change the hex (41 41 41 41) to whatever you wish to detect different attacks.

**alert ip $EXTERNAL_NET any -> $HTTP_SERVER 80 (msg:"Web Server BOF Detected (lot's of AAAAs)"; content:"|41 41 41 41|"; dsize:>1024; sid:1000009;)**

```
BUFFER OVERFLOW ATTACK AND EXPLOIT WEB SERVER ALOT OF MALWARE USE HEX SO THIS IS SEARCHING FOR ALOT OF A PARTICULAR HEX BYTES AND THIS IS SEARCHING FOR ANYTHING BIGGER THAN 1024 BYTES
```

To test this, we use the command ```$sudo hping3 -E exploit -d 2048 192.168.8.202 -p 80```