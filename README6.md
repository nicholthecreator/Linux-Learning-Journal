# Linux Learning Journal

## Day 5 - Linux Package Management, Software Installation & Repositories

### Objective
This lesson was about understanding how Linux manages software packages, how applicatons are installed and removed, and how repositories provide access to software. I also explored how to update installed packages, verify installations, and maintaina  Linux system.

### Commands Practised
| Command | Purpose|
| -------| --------|
|sudo apt update| Refreshes the package information from configured repositories.|
|sudo apt upgrade| Installs available upgrades for installed packages.|
|apt search git|Searches for availabke software packages.|
|apt show git|Shows detailed information about a package.|
|sudo apt install tree|Installs the tree package.|
|which tree| Shows the location of the tree executable.|
|tree --version| Dsiplays the installed version of tree.|
|sudo apt install curl|Installs the curl package.|
|curl --version| Displays the installed curl version.|
|sudo apt install cowsay| Installs the cowsay application.|
|cowsay -f dragon "Wizzy Baby"| Displays a message using the dragon character.|
|sudo apt remove cowsay| Removes cowsay package while generally retaining configuration files.|
|sudo apt purge cowsay| Removes the package and its package-managed configuration files.|
|dpkg -l| Lists packages recorded in the dpkg database.|
|apt list --upgradable| Lists installed packages with available upgrades.|
|apt policy openssh-server| Shows package versions and repository information.|
|sudo apt autoremove| Removes automatically installed packages that are no longer required.|
|cat /var/log/apt/history.log| Displays APT installation, removal, and upgrade history.|

### Concepts Learnt

#### Understanding Linux Packages

A package is a collection of files used to install and manage software on a Linux system. Ubuntu uses the APT package management system to install, update, and remove software. </br>
Some examples of packages I explored include:
- tree
- cowsay
- curl
- git
- openssh-server

I learnt that package managers simplify software installation by handling dependencies and obtaining packages from configured repositories.

#### Updating & Upgrading Software

I explored two important commands:
```bash
sudo apt update
sudo apt upgrade
```
Although these commands are related, they perform different tasks.</br>

**apt update**
Refreshes the local package index so the system which package versions are available from its configured repositories.</br>

**apt upgrade**
Installs available upgrades for installed packages without removing existing packages. </br>

This helped me understand why regularly checking for updates is important for system maintenance and security.

#### Searching for Software
Before installing applications, I learnt how to search for packages and and inspect their details.</br>
Commands used:
```bash
apt search git
apt show git
```

The `apt search` command searches available package information
