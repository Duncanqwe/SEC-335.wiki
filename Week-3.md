## Class Activity 3.1 - DNS Enumeration

* To generate ssh keys in kali: ssh-keygen -t rsa` (keys are stored /home/"user"/.ssh/)
* To remove empty outputs from bash scripts use `grep -v '^[[:space:]]*$'` [here](https://recoverit.wondershare.com/linux-recovery/bash-remove-empty-lines.html#:~:text=Method%202%3A%20Remove%20Blank%20Lines,line%20that%20meets%20a%20pattern.)
* To only see open ports use `--open` [here](https://security.stackexchange.com/questions/227492/how-to-only-display-open-ports#:~:text=Specify%20%2D%2Dopen%20to%20only,an%20overwhelming%20number%20of%20them.)
* Skip host discovery
* Use a grepable output to send results to dns-servers2.txt
* Only scan for a single TCP port across 10.0.5.0/24
* Only report "open" ports
* `sudo nmap -Pn --open 10.0.5.0/24 -p 53 -oG  dns-servers2.txt; grep -oP '(?<=Host: )\S+' dns-servers2.txt | sort -u`
* For a reverse lookup with nmap use
* `sudo nmap -sL --dns-servers 10.0.5.22 10.0.5.0/24 | awk '/Nmap scan report for/{if($6 != "") print $5, $6}'`
* Zone Transfer
* `cat zt.txt | grep -E '([A-Za-z0-9.-]+)[[:space:]]+([0-9]+\.[0-9]+\.[0-9]+\.[0-9]+)' | awk {'print $1"\t\t\t"$5'} | grep -v ";"`
* Extremely useful when using Regex for explanations [Regex Tester](https://regex101.com/)

## Assignment 3.1 - Powershell and DNS
* code uploaded check week three


## Assignment 3.2 - DNS uses TCP and UDP
* NMAP scan of port 53 TCP/UDP
* `sudo nmap -sT -sU -p 53 10.0.5.22`
* Repeat TCP packets with NSLookup
* `nslookup -vc 10.0.5.21 10.0.5.22`
* When doing a zone transfer with wireshark make sure to use dig