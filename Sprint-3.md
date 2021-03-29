# Deliverable Statement:
* Sprint 3 is continuing to use BurpSuite and also exploring DVWA. Nessus may also be used again.

# Objectives:
* Continue exploring BurpSuite on DVWA
* Begin exploring DVWA and exploiting it
* Continue using Nessus on DVWA
* (Blank for now)
* Documentation
* Demo

# Tasks:
* [Project Board](https://github.com/bgates17/CCC-410-Capstone/projects/3)

# BurpSuite on DVWA:
* For reference, DVWA Security was set to "low"
## Scan With Credentials
* I had previously done a scan using Burp on DVWA however I didn't give the credentials to log into DVWA so the scan came up short
* You can add credentials to the scan using the "application login" tab. (admin/password)
### Results
* 6 High Severity Vulnerabilities
* 22 Medium Severity Vulnerabilities
* 5 Low Severity Vulnerabilities
* 117 Informational Vulnerabilities
### Key Information From Scan
* Cleartext submission of "password" as the password in /brute file path
* Numerous XSS issues
* Lots of informational issues that could be used to exploit
## Proxy on DVWA
* Using the proxy tab like in sprint 2, we can see some issues with DVWA
* Browsing to HTTP://192.168.1.62/DVWA
### Results
* I can log in using admin credentials, however, Burp can get the username and password by intercepting the unencrypted packet
* Burp can also intercept anything happening on the web page. I logged in using brute force and Burp Proxy got the credentials.

# Exploiting DVWA:
## Brute Force
* Using the information from the Burp Scan, we know the password is "password"
* After a few guesses, I figured out the username was "admin"
* John the Ripper or hydra could be used to find credentials if they weren't as easily guessable
## Command Injection
* 