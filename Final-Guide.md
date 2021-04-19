# Penetration Testing Guide
## Overview:
* This guide will take you through the setup process of Kali Linux, Metasploitable, BadStore, and DVWA. 
* It will also go over the basics of Metasploit, BurpSuite, and Nessus; Using them to assess vulnerabilities on our target machines.
* We will also do some basic exploitations on our three target machines(for educational purposes only).

## Setup:
### VMWare:
* Download VMWare from [here](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html).
### Kali Linux:
* Download the Kali Linux 2019 ISO file from [here](https://www.kali.org/downloads/) and put it in a folder with your other VM's.
* Open VMWare and click "Open a virtual machine". Then, browse to the downloaded Kali ISO(or VMX) and click open on it.
* You can edit the virtual machine setting as you wish, but make sure all the VM's are on the same network(ex. VMnet0).
* Username should be "root" and password should be "toor".
### Metasploitable2:
* You can download metasploitable2 from [here](https://docs.rapid7.com/metasploit/metasploitable-2/).
* Set up the VM as we did with Kali Linux.
### BadStore:
* Download BadStore from [here](https://www.vulnhub.com/entry/badstore-123,41/) and set up same as before.
### DVWA:
* Either create another Kali Machine for DVWA or use the same Kali as set up before.
* Once the machine is set up, follow [this guide](https://www.yeahhub.com/install-dvwa-kali-linux/) to add DVWA.

## Assessing Vulnerabilities:
### Metasploit on Metasploitable
* Open up the metasploit console in terminal on our Kali Linux box by typing `msfconsole`
* Next, run a simple port scan on our target with the following command(192.168.1.83 is my target's IP. Switch with yours):
```
db_nmap -v -T4 -PA -sV --version-all --osscan-guess -A -sS -p 1-65535 192.168.1.83
```
* Now, we can see the list of open ports by typing `services`.

### BurpSuite

### Nessus


## Exploiting Target Machines:
### Metasploitable

### Badstore

### DVWA:


## Notes:

## Sources:
