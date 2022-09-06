# Week 2

## Scanning Goals

Look for spcific system adn applications to target during step 2 (Vulnerablility Scanning) of the Pen-Test Method

By:
* Finding Live hosts on the network
>*  ICMP (ping) and/or TCP/UDP network scans
* Finding open ports on those live hosts
>* TCP/UDP hos port scans
* Gathering additional information IPS/IDS and Firewalls
>* Examining results and output from the scan tools

## Finding Live Hosts: ICMP and Ping

*ICMP – Internet Control Messaging Protocol
>* Layer 4 Protocol – carried over IP at layer 3
>* Health and maintenance protocol
>* Not intended to carry user data – just system messages
* Ping is the most directly used ICMP command

* The destination port is a lot more important than the source port

## ICMP Message Type and Codes

* Ping sends:
>* ICMP Type 8, Code 0: Echo Request
* Responses
>* Type 0 Code 0: Echo Reply means Host is reachable
>* Type 3: various failure messages
* No Response
>* No network connectivity to target
>>* or
>* Router or target device dropped/ignored Echo Request

## Ping Sweep

* Scanning method using ICMP to look for live hosts across entire networks
* Pros
>* Simple and can be an effective first pass to enumerate live hosts
* Cons
>* Noisy and can be obvious to system defenders
>* Many Network Security Devices block ICMP
>* Not all systems respond to an echo request

## So how do you find live hosts if ICMP is blocked?:

* Attempt to connect to systems using TCP or UDP and see if they respond

* Pros:
>* Can be more reliable and may be less noisy if you target specific well known TCP/UDP ports

* Cons:
>* Can be slow, especially if you are testing a lot of TCP/UDP ports

* NMAP is the most widely used tool 

## NMAP

* Nmap is the “King of Scanners” according to “Hacking with Kali”

* Nmap can possibly determine 
>* The computers that are active on the target network, 
>* Listening ports
>* What service is running on those ports (e.g. HTTP not on port 80)
>* Operating system (meh)
>* User credentials

## NMAP Default Scans

* Nmap does discovery with
>* an ICMP echo request, 
>* a TCP SYN packet to port 443, 
>* a TCP ACK packet to port 80, 
>* and an ICMP timestamp request. 
* Then performs a 1,000 port scan
>* NMAP has an option to do host discovery without a full port scan
>>* -sn  will only send pings and a few tcp packets to try and determine if a host is available
* -sS Syn Scan
* -T3 Normal timing
* Standard output (to monitor)
* Simple port mapping to a list of services
>>* nmap-services

