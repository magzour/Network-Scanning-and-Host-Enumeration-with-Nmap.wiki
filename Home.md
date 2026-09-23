Welcome to the Network-Scanning-and-Host-Enumeration-with-Nmap wiki!


Project 2: Network Scanning
and Host Enumeration with
Nmap
Objective:
In this project, you’ll get to explore Nmap—an essential tool for any SOC analyst! You'll learn how
to scan networks, find active devices, and take a closer look at the services they’re running.
Mastering this skill will empower you to discover unknown devices, evaluate potential
vulnerabilities, and monitor unauthorized access attempts. Let’s dive in and get started on this
exciting journey!
Required Tools / Prerequisites
● Basic knowledge of networking (IP addresses, ports, protocols)
● A computer with:
1. Nmap (free download: https://nmap.org/download.html)
2. Terminal/Command Prompt access
3. Notepad or VS Code (for notes/documentation)
Quick Reference: Linux Command Basics
● If you're on macOS or Linux (or using WSL), here are some commands to help navigate
the terminal:
2
Instructions
Step 1: Install Nmap
1. Visit the official Nmap website: https://nmap.org/download.html

<img width="2021" height="1344" alt="image" src="https://github.com/user-attachments/assets/bdb7dd0e-49e5-4ceb-b30c-3aa19da4f66f" />

Choose the appropiate installer ( I will be choosing Windows)

<img width="1469" height="476" alt="image" src="https://github.com/user-attachments/assets/5e24c765-4159-46be-82d5-f7abb725e234" />

NExt pick the .exe file for the installer you need
            - You leave everything as the default when you begin the installer wizard


Once nmap is installed you will open up the cmd window via the search bar in windows and run an ipconfig command

<img width="1202" height="1195" alt="image" src="https://github.com/user-attachments/assets/43e31f25-9b41-4e14-bd3e-6decfe1c9275" />


<img width="2303" height="1431" alt="image" src="https://github.com/user-attachments/assets/493d5f9a-2ff3-4fe8-b4c8-af0e52cb25ab" />

             - When we run the ipconfig it will list the network configuration for the machine, including the ip address, subnet mask and default gateway

              - Our local ip address will be listed on the IPv4 Address line.

<img width="1331" height="758" alt="image" src="https://github.com/user-attachments/assets/cd2bfd90-aa22-497d-b1db-1f444249bacf" />

                - You will also find the subnet mask which will tell us what our subnet range is.

                 - We figure on the range by converting the subnet mask octet's into binary numbers

255 in binary is 11111111 (8 ones)

255 in binary is 11111111 (8 ones)

252 in binary is 11111100 (6 ones)

0 in binary is 00000000 (0 ones)

If you add up the ones (8 + 8 + 6 + 0), you get exactly 22.

Which makes the subnet mask range 10.120.152.0/22

                  - You can also use the an Ip subnet calculator like the one here
                                https://www.calculator.net/ip-subnet-calculator.html


Results for ipconfig
        - IPv4: 10.120.155.250
        - Subnet Mask: 255.255.252.0
        - Subnet Range: 10.120.152.0/22


3. Scanning for active devices

     - We will now begin a ping scan to find live hosts on our network. 

                  -sn (No port scan) A ping scan can help us find which devices are active on the network without doing a port scan.

                  ** NOTE: In order to run a ping -sn scan you will need nmap installed

<img width="938" height="760" alt="image" src="https://github.com/user-attachments/assets/82770370-2a80-441c-bb6f-cca7bbcabdcd" />


On this network we only have one active host

<img width="921" height="721" alt="image" src="https://github.com/user-attachments/assets/342bb715-3c64-44c9-b3c6-122b976c8b78" />

We will next run an nmap scan on the active host but will add the -sV flag
             " nmap -sV 192.168.1.1 "

        -sV (Nmap) Service/Version detection: This flag when added to the nmap command will scan open ports and will try to indentify the specific services and their versions that are running on each of the ports that were scanned.

<img width="949" height="755" alt="image" src="https://github.com/user-attachments/assets/08ccb947-af3d-4818-9139-4c4175c3e8b3" />

      - This listed the open ports as
                  * 135/tcp
                  * 139/tcp
                  * 445/tcp
                  * 2179/tcp
                  * 5432/tcp
       - Not listed: 995 closed TCP ports.
       - This tells us that only 5 ports are open based on the 1000 ports that were scanned.


Services ( ?: When there is a question mark after a service it means that it could not confirm the service from the port scan)
    - Port 135: msrpc
    - Port 139: netbios-ssn
    - Port 445: microsoft-ds?
    - Port 2179: vmrdp?
    - Port 5432: postgresql

If we wanted to save our port scans we can enter the following flags to the command -oN *(scan_results.txt) 192.168.1.1

   - You can name the file what you need when saving it
        - I have saved the file to my documents folder
              - nmap -sV -oN C:\Users\"ENTER USER NAME"\Documents\scan_results.txt 192.168.1.1

- You can open it any application needed.

<img width="1634" height="945" alt="image" src="https://github.com/user-attachments/assets/4c9a4713-ecc6-4249-aaee-77f747b21c83" />



*** I have changed to my private network ***

-IPv4: 192.168.1.183
-Subnet Mask: 255.255.255.0
-DEfault GAteway: 192.168.1.1

nmap -sV 192.168.1.1

<img width="1064" height="322" alt="image" src="https://github.com/user-attachments/assets/2a19db29-7c4e-4b01-b5a6-a0fec95ad86c" />

nmap -sn 192.168.1.1/24

<img width="837" height="645" alt="image" src="https://github.com/user-attachments/assets/a5e48b29-804b-45b1-9946-5fc948902503" />


I choose one of the ip address from the -sn scan 192.168.1.226

nmap -sV 192.168.1.226

<img width="885" height="135" alt="image" src="https://github.com/user-attachments/assets/0cf34493-2b36-4451-8784-c3fc0d7f0648" />

   ** The scan was taking a while and was able to find online that since the device I am scanning is an Apple device the firewalls on the mahine will drop packets on closed ports rather than rejecting them which is why it was taking longer as expected.

- We will no be doing a -sV scan on a differnet Ip address.
     nmap -sV 192.168.1.1

<img width="1069" height="350" alt="image" src="https://github.com/user-attachments/assets/9bf2178c-25f2-4f3e-83c7-25fa0fcadc1f" />

Now that we have a scan of 192.168.1.1 we will be saving the scan results like we did before.

we get the following when we combine the two scan results and create a table in Excel

<img width="807" height="910" alt="image" src="https://github.com/user-attachments/assets/4d196cfa-77b3-4b8d-9a00-5ac96bd55d4d" />

Since we are now able to do more of a deep dive since we are on our home network we will be doing a targeted scan on 192.168.1.183 specifically port 445 and 2179

we will do this by adding -sC to the script
    -sC stands for scan the the C refers to the common or default set of NSE scripts)

<img width="1071" height="560" alt="image" src="https://github.com/user-attachments/assets/f2c43515-0dbb-4d8f-870d-01518f62d8d8" />


The script did not provide us any more information.

** There were other scripting option that I tried but they were not able to provide the information I was looking for. 
       nmap -sV -O --script smb-os-discovery,smb2-capabilities -p 135,139,445 192.168.1.183

nmap -A -p 135,445,2179 192.168.1.183

<img width="2303" height="1115" alt="image" src="https://github.com/user-attachments/assets/ee9d105a-ff2a-43ef-8638-d7e58b7cc18c" />

We do not need the version for these specific services to continue with this project.


We will now be doing a deep dive on one of the ip addresss.

nmap -O 192.168.0.181 -oN task1_os_detection.txt

<img width="962" height="416" alt="image" src="https://github.com/user-attachments/assets/26dd5387-f93f-4a3c-934d-ad440d86fd1c" />
Lets break the script down.

            -O: This flag option allows you to identify the operating system in use, making it easier to nalyze your targets

             -oN: The -oN will allow us to save the results as the format we want.

Field | Value
Target IP: 192.168.0.1
Detected OS: Too many fingerprints match this hose to give specific OS details
MAC Address: 00:84:1E:A5:DC:21 (Cisco Meraki)
Network Distance: 1 hops

Task 2: TCP SYN Scan

We will be using the same ip from the previous step 192.168.0.1

nmap -sS 192.168.0.1 -oN task2_syn_scan.txt

Lets break down the sciprt
      - sS: TCP SYN scan is known for being stealthy and fast, which makes it ideal for this task.

      -oN: Saves the output into the format of our choosing

<img width="1053" height="379" alt="image" src="https://github.com/user-attachments/assets/34a9d619-71d8-4362-92cd-02b494e3b457" />
