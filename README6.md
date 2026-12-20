# Linux Learning Journal

## Day 5 - Linux Package Management, Software Installation & Repositories

### Objective
This lesson was about understanding how Linux manages software packages, how applicatons are installed and removed, and how repositories provide access to software. I also explored how to update installed packages, verify installations, and maintain a  Linux system.

### Commands Practised
| Command | Purpose|
| -------| --------|
|sudo apt update| Refreshes the package information from configured repositories.|
|sudo apt upgrade| Installs available upgrades for installed packages.|
|apt search git|Searches for available software packages.|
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

The `apt search` command searches available package information, while `apt show` displays details such as the package description, version, and dependencies.
These commands help administrators understand what they are installing.

#### Installing & Verifying Software
I practised installing software using APT.</br>
For example:
```bash
sudo apt install tree
```
After installation, I verified the executable using:
```bash
which tree
tree --version
```
I also created a practise directory containing folders and files, then used `tree` to display its structure.
This demonstrated how Linux applications can be installed and used directly from the terminal.

#### Removing Software
I explored how to remove installed applications using:
```bash
sudo apt remove cowsay
```
I also learnt:
```bash
sudo apt purge cowsay
```
The main difference is that `remove` generally keeps package configuration files, while `purge` deletes package-managed configuration files.</br>

This helped me understand how administrators manage software that is no longer required.

#### Software Repositories
Repositories are sources from which Ubuntu obtains software packages and updates.</br>
I explored the system configured package sources using:
```bash
ls etc/apt/sources.list.d/
```
I learnt that Ubuntu uses configured repositories to make software installation and maintenance more convinient. Using trusted repositories also helps reduce risks related to downloading software from unknown sources.

#### Package Dependencies
Some application require additional packages to function correctly. These are called dependencies.</br>
I explored package dependencies using:
```bash
apt show git
```
I learnt that APT can automatically identify and install required dependencies when installing software.

#### Package Maintenance & Security
I practised checking for available software upgrades using:
```bash
apt list --upgradable
```
I also explored package maintenance using:
```bash
sudo apt remove
```
Another useful command was:
```bash
cat /var/log/apt/history.log
```
This allowed me to explore the history of package installations, upgrades, and removals.</br>

I learnt that keeping software updated is an important part of maintaining a secure Linux systems, although updates alone do not guarantee security.

### Practical Exercises
During this lesson I practised:
- Refreshing package information using APT.
- Upgrading installed software.
- Searching for available packages.
- Viewing packages descriptions and dependencies.
- Installing software using the terminal.
- Verifying installed applications.
- Removing unneccessary software.
- Exploring Ubuntu software repositories.
- Checking available package upgrades.
- Reviewing package management history.
- Experimenting with different cowsay characters.

### Reflection
Today's lesson helped me understand how software is installed and managed in Linux. I found it interesting that Ubuntu uses package managers and repositories to simplify tasks that often require separate installers in other operating systems. Practising with commands such as `apt install`, `apt upgrade`, `apt remove`, and `apt upgrade` gave me a better understanding of how administrators maintain their systems. I particularly enjoyed experimenting with cowsay because it made the lesson more engaging while allowing me to explore different command options. Now I feel more confident installing, updating, and managing software through the Linux terminal.

<img width="1280" height="800" alt="day5" src="https://github.com/user-attachments/assets/bfb26258-3a59-406c-933c-baadb4f21202" />
<img width="1280" height="800" alt="day5 4" src="https://github.com/user-attachments/assets/93bf10a9-b39a-4aee-a3e1-4268976b2c75" />
<img width="1280" height="800" alt="day5 3" src="https://github.com/user-attachments/assets/ec224111-c629-420d-9fd0-e0d69c44de53" />
<img width="1280" height="800" alt="day5 2" src="https://github.com/user-attachments/assets/419580aa-086e-412e-86f5-17bad9411bda" />
<img width="1280" height="800" alt="day5 1" src="https://github.com/user-attachments/assets/6a7dedd7-3471-406c-82d9-c3153b603c3a" />
<img width="1280" height="800" alt="day 5 6" src="https://github.com/user-attachments/assets/419b1397-b214-4370-9307-58d665a957ba" />
<img width="1280" height="800" alt="day 5 5" src="https://github.com/user-attachments/assets/23ae259b-070d-45a2-a058-43bb70bda613" />




                                                                          
