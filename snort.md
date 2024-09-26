### BUFFER OVERFLOW
a **BUFFER OVERFLOW** takes advantage of overflowing the memory of a service by padding an area with garbage hex so they can drop there payload

* Below is a simple snort rule to detect a simple BOF attack, you can change the hex (41 41 41 41) to whatever you wish to detect different attacks.

```
alert ip $EXTERNAL_NET any -> $HTTP_SERVER 80 (msg:"Web Server BOF Detected (lot's of AAAAs)"; content:"|41 41 41 41|"; dsize:>1024; sid:1000009;)
```

* This is an alert for a simple buffer overflow attack to exploit web server
  * alot of malware use hex like this, so this alert is searching for several particular hex bytes in a row and its searching for packets bigger than 1024 bytes

To test this, we use the command ```$sudo hping3 -E exploit -d 2048 192.168.8.202 -p 80```
And we get a log similar to this

![{F2BA83FF-53ED-4BBD-95D5-61909B88C692}](https://github.com/user-attachments/assets/1026b764-b11d-458c-8177-a3440a7d3016)
