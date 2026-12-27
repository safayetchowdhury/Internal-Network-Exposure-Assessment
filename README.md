# Internal-Network-Exposure-Assessment
A home lab walkthrough of a simulated penetration test, built to learn how real pentest reports are structured and written.

# Internal Network Exposure Assessment (Lab Simulation)

## What this is

A few weeks ago, **Patrick (CIO and co-founder of REBYC Security)** shared a real penetration test report with me so I could learn how these things are actually written. I read through it closely and decided the best way to really understand it was to build one myself, start to finish, using my own home lab.

This report is the result. The target, Mayor Labs, is not a real company. Everything here was tested on two virtual machines I set up myself, with no real client, no real data, and nothing connected to the outside world.

## How I set up the lab

I used two virtual machines:

- **Kali Linux**, as the attacker machine
- **Ubuntu Server**, as the target

Both machines were connected through a private, isolated network inside VirtualBox, so none of this ever touched the internet or any real system. I gave each machine a static IP address on that internal network so they could reach each other, and confirmed the connection worked before running any tests.

## Step 1: Scanning the target

The first thing I did was run an Nmap scan against the Ubuntu machine to see what services it was exposing to the network:

```
nmap -sV -sC 192.168.56.11
```

<p align="center">
<img width="1050" height="463" alt="image" src="https://github.com/user-attachments/assets/80359da9-7dd7-46d8-9844-0f7a4ce031cf" />
</p>


This showed two open services: SSH, running OpenSSH, and an Apache web server. Neither of these is necessarily a problem on its own, but any open service is something a real attacker would try to use as a way in, so it's worth flagging and reviewing.

## Step 2: Checking how SSH handles logins

Next, I looked at the SSH configuration file to see how it handled authentication:

```
sudo cat /etc/ssh/sshd_config | grep -iE "permitrootlogin|passwordauthentication"
```

The relevant settings were commented out, which means Ubuntu was just using its default behavior. The default already allowed password login, so I set PasswordAuthentication to yes explicitly to make the finding clear and documented, then restarted the SSH service and checked again:

```
sudo nano /etc/ssh/sshd_config
sudo systemctl restart ssh
```

<p align="center">
 <img width="1050" height="300" alt="image" src="https://github.com/user-attachments/assets/1d7d564d-8214-4d14-9451-4f925f37ee56" />
</p>

This confirmed that password-based login was active. That matters because it means someone could try to guess a password directly over SSH instead of being required to use a private key, which is a much weaker form of protection.

## Step 3: Writing it up

Once I had both pieces of evidence, I wrote each one up the way a real pentest report does: what was tested, what it found, why it matters, and how to fix it. I also rated each finding and mapped it to real security frameworks, MITRE ATT&CK, NIST 800-53, and CIS Controls v8, so the findings connect to standards actually used in the industry, not just my own opinion of what's risky.

## Why I built this

I'm working toward a career in cybersecurity, and reading about pentesting is one thing. Actually setting up the lab, running the scan, reviewing the configuration, and writing up the findings the way a professional would is a completely different skill. This was my attempt to go through that whole process myself, start to finish.

## Thank you

Thanks to Patrick for sharing the original report that got me started on this. Seeing how a real report is structured made a real difference in putting this one together.

## What's in this repo

- `Mayor-Labs-Internal-Network-Exposure-Assessment.pdf` — the full report
- `Evidence` — the screenshots referenced above and in the report
