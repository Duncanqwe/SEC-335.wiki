# Exploiting pippin.shire.org (10.0.5.25)

First, I scanned all open ports
* `sudo nmap -sV 10.0.5.25`
![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/5a2190c3-facf-488c-9d0f-df02099a77e7)

Then I took those open ports and ran a detailed scan against them
* `sudo nmap -p 21,22,80 -A 10.0.5.25`
![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/0c4dd348-f61d-4cff-a952-fcf08ecd0f8b)

The detailed scan revealed a web service
![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/81b04b1c-058e-4e6a-9ca6-f2010b6fc3a5)

