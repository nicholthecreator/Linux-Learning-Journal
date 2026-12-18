# Linux Learning Journal

## Day 3 - Linux Networking, DNS & SSH

### Objective

Today's lesson was about understanding how Linux systems communicate over networks, identifying network configurations, troubleshooting connectivity issues, and exploring remote server administration using SSH.

### Commands Practised

|Command       |       Purpose                    |
|---------------------|-------------------------|
|hostname             |     Displays the system's hostname.      |
|hostnamectl          |    Shows detailed system and hostname information. |
|ip addr              |    Displays network interfaces and addredsses.  |
|hostname -l          |     Shows IP addresses assigned to the system.    |
|ip link              |     Displays network interfaces and their status.    |
|ping                 |     Tests network connectivity.      |
|ip route             |     Displays the routing table and default gateway.    |
|cat /etc/resolv.config |   Displays DNS resolver configuration.      |
|resolvectl status      |   Shows detailed DNS settings.    |
|systemctl status SSH   |   Checks the SSH service status.    |
|systemctl start SSH     |  Starts the SSH service.    |
|systemctl enable SSH  |    Enables SSH at startup.    |
|ss -tulpn           |      Displays listening ports and network sockets.    |
|ssh localhost       |      Establishes an SSH connection to the local machine.    |

### Concepts Practised

#### IP Addresses & Network Interfaces

An IP address identifies a device on a network, enabling communication withnother devices. Using `ip addr`, I learnt how my Ubuntu server's network interface and  assigned IP addresses. </br>

I also explored the difference between:</br>
- `lo`: loopback interface used for local communication.
- `enp0s3`: a virtual network interface used by my Ubuntu server in Virtual Box.

#### Network Connectivity
I practised using the `ping` command to check whether my server could communicate with other systems.</br>
Commands used: </br>

```bash
ping 127.0.0.1 
ping 8.8.8.8
ping google.com
```

These tests helpmed me understand the difference between local connectivity , internet connectivity, and domain name resolution.

#### DNS (Domain Name System)

DNS translates human-readable domain names into IP addresses. For example, when accessing google.com, DNS  helps the computer to identify IP address associated with that domain. </br>
I explored DNS configuration using: </br>
```bash
cat /etc/resolv.conf
resolvectl status
resolvectl query google.com
```

These commands helped me understand how Linux resolves domain names and how DNS issues can be resolved.

#### Routing & Default gateway

Routing determines how network traffic reaches its destination. </br>
I used:
```bash
ip route
```
to inspect the routing table and identify the default gateway used by my Ubuntu server.

#### SSH (Secure Shell)

SSh is a network protocol that allows administrators to securely access and manage computers remotely. It commonly operates on TCP port 22.
I practised checking SSH service using:
```bash
systemctl status ssh
```
When the service was inactive, I learnt how to start it:
```bash
sudo systemctl start ssh
```
I also enabled SSH to start automaticlally
```bash
sudo systemctl enable ssh
```
This introduced me to basic remote server administration.

### Practical Exercises

During this lesson I practised.
- Identifying my server's hostname.
- Checking network interfaces and IP addresses.
- Testing network connectivity using ping.
- Exploring DNS configuration and resolution.
- Identifying the default gateway.
- Checking SSH service status.
- Starting and enabling the SSH service.
- Exploring SSH connections and listening ports.

### Challenges encountered

One challenge I faced was discovering my SSH service was inactive. After checking its status using `systemctl`, I learned how to activate the service and enable it to run automatically during system startup. This helped understand that installed services are not neccessarily running and that administrators should verify their operational status.

### Reflection

Today's lesson helped me understand how Linux communicates with other devices and how different networking components work together. I found DNS particularly interesting because I could see how domain names are translated into IP addresses using commands like `resolvectl`. I also encountered my first SSH service issue, which gave me an opportunity to practise troubleshooting instead of simply following instructions. Overall, this lesson made me comfortable checking network configurations and understanding how Linux servers are managed remotely.

<img width="1280" height="800" alt="day 3 5" src="https://github.com/user-attachments/assets/3848eea8-d459-43d8-ad32-e452b40e61ba" />
<img width="1280" height="800" alt="day 3 4" src="https://github.com/user-attachments/assets/beba3143-06c7-4cf1-8c0f-f8fd126a92f5" />
<img width="1280" height="800" alt="day 3 3" src="https://github.com/user-attachments/assets/917575fd-e56d-40da-a850-2e989bd161ab" />
<img width="1280" height="800" alt="day 3 2" src="https://github.com/user-attachments/assets/d7c6d497-6312-466c-9299-fecd37d18224" />
<img width="1280" height="800" alt="day 3 1" src="https://github.com/user-attachments/assets/4c676c61-5386-437b-b899-7b85b28b4c31" />



