# Deliverable Statement:
* Sprint 2 is mainly figuring out BurpSuite and exploring either DVWA or Badstore. Also, Nessus will be explored.

# Objectives:
* Create my own backdoor on Metasploitable
* Move on to Burpsuite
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

# BurpSuite:
## Installation and Free Trial Key
* I needed to apply for the professional edition of Burp in order to get the scanning tools I wanted. This took a few days, but I eventually got a license key.
* I downloaded the installer and ran it with ` bash (filename) `
* Then I went through the installer using all the defaults.
* I then had to set the license file which I downloaded from my email.
* The free trial was given to me for a month (until 04/09/2021)

## Scanning DVWA
* Click on "new scan" and set the target to "HTTP://192.168.1.62/DVWA"
### Results
* There were 1(high risk), 0(medium risk), 1(low risk), and 3(informational) vulnerabilities.
* There wasn't much revealed other than a clear-text password submitted of "password", the communications being unencrypted, a cookie without HTTPOnly flag set (allows for XSS attack), and a lot of information about XSS and SQL injection being a potential risk.

## Scanning BadStore
* Click on "new scan" and set the target to "HTTP://192.168.1.31"
* A lot more vulnerabilities were shown than the scan on DVWA.
### Results
* There were 13(high risk), 1(medium risk), 4(low risk), and 58(informational) vulnerabilities.
### High Risk (not all shown)
* Clear text password of "passwd"
* "searchquery" parameter is vulnerable to SQL and XSS ("etsix<script>alert(1)</script>knt5p")
* "fullname" parameter is vulnerable to SQL and XSS ("v4ikw<script>alert(1)</script>us7yclpvzu7")
* "email" parameter is vulnerable to SQL and XSS ("g3vmg<script>alert(1)</script>v3nk7txtshg")
* "vnewpasswd" and "newemail" are vulnerable to SQL and XSS
### Medium Risk
* TLS Certificate is not trusted and it has expired
### Low Risk (not all shown)
* Unencrypted communications
* Password autofill enabled

## Monitoring Traffic on BadStore Using Proxy
* Using the Proxy tab on Burp I can monitor the packets going to and from badstore.
* Using the embedded browser for testing purposes, I can get a sense of how the proxy tab works.
* First I can browse to 192.168.1.31 and see all the packets coming in.
* If I want to get some information I can try logging into the admin account while listening.
* The raw packet is intercepted as shown below:
```
POST /cgi-bin/badstore.cgi?action=login HTTP/1.1
Host: 192.168.1.31
Content-Length: 38
Cache-Control: max-age=0
Upgrade-Insecure-Requests: 1
Origin: http://192.168.1.31
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/88.0.4324.150 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Referer: http://192.168.1.31/cgi-bin/badstore.cgi?action=loginregister
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9
Connection: close

email=admin&passwd=Welcome&Login=Login
```
* This includes the login information in unencrypted clear-text
# Exploiting BadStore:
## URL
### Robots.txt
* In Burp I went to the (Target/SiteMap/Badstore) tab to look for information.
* I found a directory on badstore that was (/robots.txt)
* In the URL I went to (192.168.1.31/robots.txt) to see what was on the page.
* The page listed a few more directories that were "disallowed" but still worked.
* Directories included (/upload, /supplier, /cgi-bin, /backup, /scanbot)
### Supplier and Accounts
* I browsed to 192.168.1.31/supplier which led to another page /accounts. (192.168.1.31/supplier/accounts)
* The information on this page seemed to be usernames and passwords as listed below. They also seem to be encrypted.
```
1001:am9ldXNlci9wYXNzd29yZC9wbGF0bnVtLzE5Mi4xNjguMTAwLjU2DQo=
1002:a3JvZW1lci9zM0NyM3QvZ29sZC8xMC4xMDAuMTAwLjE=
1003:amFuZXVzZXIvd2FpdGluZzRGcmlkYXkvMTcyLjIyLjEyLjE5
1004:a2Jvb2tvdXQvc2VuZG1lYXBvLzEwLjEwMC4xMDAuMjA=
```
* After a quick google they seemed to be encrypted with Base64
* Results of decryption below
```
joeuser/password/platnum/192.168.100.56
kroemer/s3Cr3t/gold/10.100.100.1
janeuser/waiting4Friday/172.22.12.19
kbookout/sendmeapo/10.100.100.20
```
* We now have supplier credentials and IPs

## Accounts
### Resetting Password
* You can reset the password for any account and all you need is the username and security color. There are only a few colors to choose from so basically you can trial and error until the password gets reset. The passwords get reset to "Welcome".
* I reset the "admin" password so now the admin credentials are "admin":"welcome"
### Admin Account
* After logging in with the Admin credentials I can now access a lot more
* By going to (192.168.1.31/cgi-bin/badstore.cgi?action=admin) I have a few options. This includes:
```
View sales reports
Reset user password
Add user
Delete user
Show current users
Troubleshooting
Backup databases
```
## Admin Account Usage
### Sales Reports
* Information included is:
```
Date
Time
Cost
Count
Items
Account
IP
Credit card number
Expiration date
```
### Reset Password Tab
* This tab can reset any users password including its own. The good thing about this tab is that you can see all the usernames and it basically gives you access to all the accounts.
### Add and Delete User
* This tab is pretty self-explanatory. Add or delete users...
### Show Current Users
* This tab gives you all the usernames, encrypted passwords, password hints, full names, and roles.
* We now have access to all accounts
### Troubleshooting
* This tab gives us a lot of information about the server. (Some info is important)
```
Server: Apache/1.3.28 (unix) mod_ssl/2.8.15 OpenSSL/0.9.7c
Remote Port: 43640
Root Document Path: /usr/local/apache/htdocs
```
### Backup Databases
* This button allows us to backup the user information and order data to 192.168.1.31/backup giving us access to this data without having admin access.

## Getting SSH access