If we are doing an nslookup for something but it returns NXDOMAIN use the following example: `nslookupup 10.0.5.23 10.0.5.22'
> this will allow you to nslookup on a specific dns server for a specific IP

How to make a custom wordlist with [https://null-byte.wonderhowto.com/how-to/hack-like-pro-crack-passwords-part-5-creating-custom-wordlist-with-cewl-0158855/](cewl)

Cewl syntax for scrapping websites: `cewl -w samwise.txt -d 1 -m 5 http://10.0.5.21/bios/samwise/`
> -w is to write to a specific file

> -d is how many pages deep into the website you need to go

> -m is the minimum amount of characters in the word

Use `dirb (http://site)` to find any hidden directories

> make sure to look at all results

How to [https://www.putorius.net/brute-force-attacks-hydra-rsmangler.html](brute force) with hydra


## Breaking into kali:

* Reboot your kali box and hit spacebar to open the boot menu
* press e on kali GNU/Linux
![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/618e43ff-3f33-4f3c-9002-19bef1a53179)

* Add `single init=/bin/bash` to the end of the linux line. This sets the linux box into single user mode in bash
![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/efff6d94-9a86-4796-8dee-795b3fd93b94)

### Set root password
* Press `control + x`

![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/bad7d565-87b7-4c56-9cf7-c74bbeecbf65)


* Remount root
> * `mount -rw -o remount /`
> * `passwd`

![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/f007d2d4-ae2e-4d98-ad4d-30cc3be7d845)

* Reboot and you should be able to login as root

## Password Guessing

### Cewl

* How to use cewl
* Template: `cewl http://(ip)/(location) -d (#) | grep (regex) > (file)`
* Example: `cewl http://10.0.5.21/bios/bilbo -d 1 | grep '[A-Z]' > bilbo.wordlist.txt`
* Flags:
> * -d (#) | depth

* Generating a wordlist with cewl
![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/3c8dbefc-0693-4b87-9035-3c01218db5b7)

``` 
cewl http://10.0.5.21/bios/frodo -d 1 | grep '[A-Z]' > frodo.wordlist.txt
cewl http://10.0.5.21/bios/pippin -d 1 | grep '[A-Z]' > pippin.wordlist.txt
cewl http://10.0.5.21/bios/bilbo -d 1 | grep '[A-Z]' > bilbo.wordlist.txt
cewl http://10.0.5.21/bios/samwise -d 1 | grep '[A-Z]' > samwise.wordlist.txt 
```

* Manually double check password lists
![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/f6d09d5f-0898-4d37-9ee1-24088b001d3c)


### RSMangler

* How to use RSMangler
* Template: `rsmangler --file (input_file) -m (min_length) -x (max_length) -p- -s -a -i -l -u -e --output (output_file)`
* Example: `rsmangler --file pippin.wordlist.txt -m 6 -x 15 -p -s -a -i -l -u -e --output pippin.rsmangled.txt`

```
rsmangler --file pippin.wordlist.txt -m 9 -x 12 -p -s -a -i -l -u -e --output pippin.rsmangled.txt
rsmangler --file bilbo.wordlist.txt -m 9 -x 12 -p -s -a -i -l -u -e --output bilbo.rsmangled.txt
rsmangler --file frodo.wordlist.txt -m 9 -x 12 -p -s -a -i -l -u -e --output frodo.rsmangled.txt
rsmangler --file samwise.wordlist.txt -m 9 -x 12 -p -s -a -i -l -u -e --output samwise.rsmangled.txt
```

![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/5c391822-71e5-495e-a346-854d0ffa66bc)

Deliverable 2. Using what you have during the reconnaissance modules, run a scan to determine any listening tcp services to include the service versions. Provide a screenshot of both your command and results.

![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/500d1c6b-6b85-4133-8a18-7bc38bfb850e)
