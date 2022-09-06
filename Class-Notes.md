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
