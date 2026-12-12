# Linux Learning Journal

## Day 2 - Linux Networking, DNS & SSH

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


