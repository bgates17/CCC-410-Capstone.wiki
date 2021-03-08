# Deliverable Statement:
* Sprint 2 is mainly figuring out BurpSuite and exploring either DVWA or Badstore. Also, Nessus will be explored.

# Objectives:
* Create my own backdoor on Metasploitable
* Move on to Burpsuite
* Test Burp on Metasploitable to get basics down
* Explore Nessus
* Try DVWA or BadStore and begin exploiting
* Documentation
* Demo

# Tasks:
* [Project Board](https://github.com/bgates17/CCC-410-Capstone/projects/3)

# Nessus:
## Scanning BadStore
* Using Nessus, I created a new scan using the default web application test scan. I set the target to my Badstore server.
### Results
* There were 6 critical, 16 high, 33 medium, and 4 low vulnerabilities on badstore.
* Some of the biggest issues are OpenSSL, Apache HTTP, and HTTP.
## Scanning DVWA
* Using a quick scan on DVWA I found a bunch of vulnerabilities.
### Results
* 2 High and 6 Medium vulnerabilities.
* Apache and HTTP seem to be the worst since they are out of date.