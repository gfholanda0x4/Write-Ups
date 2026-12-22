```
nmap -sV -sC 10.129.208.239 -T4
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-22 10:06 -0500
Nmap scan report for 10.129.208.239
Host is up (0.10s latency).
Not shown: 992 closed tcp ports (reset)
PORT     STATE SERVICE  VERSION
22/tcp   open  ssh      OpenSSH 9.6p1 Ubuntu 3ubuntu13.16 (Ubuntu Linux; protocol 2.0)
80/tcp   open  http     nginx 1.24.0 (Ubuntu)
|_http-server-header: nginx/1.24.0 (Ubuntu)
|_http-title: Did not follow redirect to http://enigma.htb/
110/tcp  open  pop3     Dovecot pop3d
| ssl-cert: Subject: commonName=enigma
| Subject Alternative Name: DNS:enigma
| Not valid before: 2026-02-18T20:33:33
|_Not valid after:  2036-02-16T20:33:33
|_ssl-date: TLS randomness does not represent time
|_pop3-capabilities: CAPA UIDL RESP-CODES PIPELINING TOP SASL AUTH-RESP-CODE STLS
111/tcp  open  rpcbind  2-4 (RPC #100000)
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
143/tcp  open  imap     Dovecot imapd (Ubuntu)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=enigma                                                                  
| Subject Alternative Name: DNS:enigma                                                                  
| Not valid before: 2026-02-18T20:33:33                                                                 
|_Not valid after:  2036-02-16T20:33:33                                                                 
|_imap-capabilities: capabilities IDLE SASL-IR LOGIN-REFERRALS LOGINDISABLEDA0001 have ENABLE LITERAL+ listed more ID IMAP4rev1 STARTTLS Pre-login post-login OK                                                
993/tcp  open  ssl/imap Dovecot imapd (Ubuntu)                                                          
|_imap-capabilities: IDLE ENABLE LOGIN-REFERRALS Pre-login have listed LITERAL+ SASL-IR more ID IMAP4rev1 capabilities AUTH=PLAINA0001 post-login OK
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=enigma
| Subject Alternative Name: DNS:enigma
| Not valid before: 2026-02-18T20:33:33
|_Not valid after:  2036-02-16T20:33:33
995/tcp  open  ssl/pop3 Dovecot pop3d
|_pop3-capabilities: CAPA UIDL RESP-CODES PIPELINING TOP SASL(PLAIN) AUTH-RESP-CODE USER
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=enigma
| Subject Alternative Name: DNS:enigma
| Not valid before: 2026-02-18T20:33:33
|_Not valid after:  2036-02-16T20:33:33
2049/tcp open  nfs      3-4 (RPC #100003)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```