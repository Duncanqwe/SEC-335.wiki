How to ping a range of IPs with NMAP: `nmap -T5 -sP 10.0.5.2-50`

How to ping a range of IPs with NMAP and export them to a text file: `sudo nmap -T5 -sP 10.0.5.2-50 | grep 'Nmap scan report for' | cut -f 5 -d ' ' > /tmp/sweep.txt`

How to ping a range of IPs with FPing and export them to a text file: