Download seclists
* `sudo apt install seclists`

On the peregrin.took account from 5.1, dump the last three entries of /etc/passwd
* `tail -n 3 /etc/passwd`

Do the same but for /etc/shadow
* `tail -n 3 /etc/shadow`

## Salt Hashing

* Format: `username:password:last_change:min_age:max_age:warn:inactive:expire:reserved`
* `$id$salt$hashed`
* `id`: Indicates the hashing algorithm used
* `salt`: A random string used to alter the hash to stop dictionary attacks
* `hashed`: The actual hashed password.

![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/949b118d-60c2-4922-a2cb-bf6ff4dfe84d)
`galadriel:$6$rounds=1000$poPWvLT/CfA/sxS/$lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/:19143:0:99999:7:::`

* Username: `galadriel`
* Password Field: `$6$rounds=1000$poPWvLT/CfA/sxS/$lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/`
* `$6$`: indicates that the hashing algorithm used is SHA-512
* `rounds=1000`: specifies the number of hashing rounds and how hash calculation is slower
* `poPWvLT/CfA/sxS/`: is the salt used in the hashing process.
* `19143`: days since January 1, 1970, the last time the password was changed
* `0`: minimum number of days between password changes
* `99999`: The maximum number of days the password is valid
* `7`: The number of days before the password expires
> * [Source 1](https://doubleoctopus.com/security-wiki/encryption-and-cryptography/salted-secure-hash-algorithm/)
> * [Source 2](https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/)
> * [Source 3](https://www.tokenex.com/blog/ab-hashing-vs-salting-how-do-these-functions-work/)

## Unshadow & Jack the Ripper

Use unshadow to make a useable file for john the ripper (JtR)
* `unshadow etc_passwd.txt etc_shadow.txt > unshadow->John.txt`

Use JtR to crack the hashes
* `john --wordlist=/usr/share/wordlists/rockyou.txt unshadow->John.txt`

[Source 1](https://www.cyberciti.biz/faq/unix-linux-password-cracking-john-the-ripper/)

![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/a0ae3aef-a607-46a2-bddb-0cfb52b6e8ef)

Reverse Engineer Galadriel passwd with python 1 liner
```
python3 -c "from passlib.hash import sha512_crypt
print(sha512_crypt.hash('BoRomir2000Z',rounds=1000,salt='poPWvLT/CfA/sxS/'))"
```
![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/79888451-79b2-40ce-be30-636614022681)

Use hashcat to crack galadriel
* `hashcat -m 1800 -a 0 -o galadriel_cracked.txt galadriel_unshadow.txt /usr/share/wordlists/rockyou.txt`
[Hashcat Wiki](https://hashcat.net/wiki/doku.php?id=hashcat)
![image](https://github.com/Duncanqwe/SEC-335/assets/70866959/4e8610b6-f0c5-4b0f-93be-71c85e9af4ae)


|  Username | Password | Service | Lab |
| ------------- | ------------- | ------------- | ------------- |
| peregrin.took | 28Peregrin | SSH | 5.1 |
| pippin | adminPippin | HTTP | 5.1 |
| bilbo.baggins | Frodo2013 | SSH | 5.1 |
| bilbo | Rivendell107 | HTTP | 5.1 |
| samwise.gamgee | Mallorn79 | SSH | 5.1 |
| samwise | RosieRosie | HTTP | 5.1 |
| frodo.baggins | Strider2020 | SSH | 5.1 |
| frodo | 1Brandywine | HTTP | 5.1 |
| gandalf.grey | gandalfrockyou | SSH | 6.1 |
| boromir | BoRomir2000Z | SSH | 6.1 |
| galadriel | galadrielarwen111 | SSH | 6.1 |

