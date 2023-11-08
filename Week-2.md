## Host Discovery
How to ping a range of IPs with NMAP: `nmap -T5 -sP 10.0.5.2-50`

How to ping a range of IPs with NMAP and export them to a text file: `sudo nmap -T5 -sP 10.0.5.2-50 | grep 'Nmap scan report for' | cut -f 5 -d ' ' > /tmp/sweep.txt`

* Had to change sweep.txt to /tmp/sweep.txt and then it would accept the output
* Always make sure to run these commands in sudo or as root

How to ping a range of IPs with FPing and export them to a text file: `sudo fping -q -a -s -g 10.0.5.0/26 >> sweep2.txt`

* In fping you need >> to get a output file

How to ping a range of IPs with Ping and export them to a text file: `for i in {2..50} ;do (ping -c 1 10.0.5.$i | grep "bytes from" | cut -f 4 -d ' ' | cut -d ":" -f 1 &) ;done > sweep3.txt`

* It is always good to combine cut and AWK
* It is very hard to figure out how to cut a specific character
* If you are cutting twice and you need to use -f, the positions reset after your first cut

I have a lot to learn with Bash but I think that it is a lot of fun to use a fairly easy to pick up. It is something that I definitely struggled with but definitely have a lot of potential with.

## Port Scanning 1

## Port Scanning 2
* How to nmap scan on a specific port: `sudo nmap 10.0.17.103 -p 3389`
* How to install remmina for Kali RDP: `sudo apt install remmina`
* Version detection on a specific port: `sudo nmap 10.0.17.103 -p 3389 -sV`
* Detailed target scan: `sudo nmap 10.0.17.23 -p 3389 -A`
* To scan a port range: `sudo nmap 10.0.17.23 -p T:1-6000`
* Version detection on port range: `sudo nmap 10.0.17.23 -p T:1-6000 -sV`
* Detailed scan on port range: `sudo nmap 10.0.17.23 -p T:1-6000 -A`