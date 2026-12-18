# Linux Learning Journal

## Day 4 - Linux Processes, Services, Logs & System Monitoring

### Objective
The aim of this was to understand how Linux manages running processes and background services, monitor system resources, and explore how logs can be used to identify and troubleshoot system issues.

### Commands Practised
|Command|Purpose|
|-------|-------|
|ps     |Displays processes associated with the current terminal.|
|ps aux |Lists running processes across the system.|
|ps aux \| grep ssh |Searches for SSH-related processes.|
|htop   |Provides real time  processes and resource monitoring.|
|free -h |Displays memory usage in a readable formatt.|
|df -h |Shows filesystem disk usage and available space.|
|lscpu |Displays processor information.|
|systemctl status ssh|Checks SSH service status.|
|systemctl start ssh| Starts the SSH service.|
|systemctl stop ssh| Stops the SSH service.|
|systemctl restart ssh| Restarts the SSH service.|
|systemctl is-active ssh| Checks whether the SSH service is active.|
|systemctl is-enabled ssh| Checks if SSH is enabled at startup.|
|journalctl| Displays system's journal logs.|
|journalctl -n 20| Displays 20 most recent journal entries.|
|journalctl -f| Displays journal entries in real time.|
|journalctl -u ssh| Displays logs associated with SSH.|
|kill PID| Sends a termination signal to a process.|
|pgrep -a sleep| Finds processes matching sleeps and shows their PIDs.|
|uptime| Shows system uptime and load averages.|
|du -sh *| Shows the disk usage of items in the current directory.|

### Concepts Learnt
#### Process Management
A process is a running instance of a process. Linux assigns each process a unique process ID (PID), which allows the operating system to identify and manage it. </br>
I explored the process management using: </br>
```bash
ps
ps aux
ps aux | grep ssh
```

These commands helped me understand how to identify running processes and inspect their information. I also learnt how to locate processes using:</br>
```bash
pgrep -a sleep
```

#### System Monitoring
System monitoring helps administrators to understand how resources are being used and identify potential performance problems.</br>
I practised using:</br>
```bash
htop
free -h
df -h
lscpu
uptime
```

These commands provide information about CPU activity, memory usage, available storage, and system uptime. I learnt that monitoring these resources when investigating slow or unresponsive systems.

#### Service Management
Linux uses systemd top manage many background services. I explored how to check and control these services using `systemctl`. </br>

Examples: </br>
```bash
systemctl status ssh
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
```

I also learnt the difference between checking whether a service is running and checking whether its starts automatically. </br>

```bash
systemctl is-active ssh 
systemctl is-enabled ssh
```

First command checks the current service state, while the second checks whether it starts automatically.

#### System Logs
Logs record system events and provide information that can help administrators investigate errors and unusual activities. I explored logs using: </br>

```bash
journalctl
journalctl -n 20
journalctl -f
journalctl -u ssh
```

These commands introduced me to viewing historical events, observing new log entries, and investigating activities related to specific services.

#### Process IDs and Job Control
Every running process has a unique Process ID (PID).
I practised creating a temporary process using: </br>

```bash
sleep 500
```

I learnt that this command creates a process that waits 500 seconds without producing any output.</br>
To identify process:</br>
```bash
pgrep -a sleep
```
To terminate it:</br>
```bash
kill PID
```

I also learnt how to pause and resume processes using:</br>
```bash
Ctrl + Z - Suspends the foreground processes.
jobs - Displays jobs managed by the current shell.
bg - Resumes a suspended job in the background.
fg - Brings a job into the foreground.
```

### Practical Exercises
During this lesson I practised:</br>

- Viewing and identifying running processes.
- Monitoring CPU, memory, and disk usage.
- Checking SSH service status.
- Starting, stopping, and restarting services.
- Checking whether services are enabled at startup.
- Viewing system logs using journalctl.
- Creating temporary processes using sleep.
- Identifying processes by their PIDs.
- Terminating processes using kill.
- Exploring background jobs and process control.

### Challenges encountered

One interesting challenge occurred when I executed: </br>
```bash
sleep 500
```

The terminal appeared unresponsive because the command produced no output. Initially, I was unsure what was happening. After exploring how the command works, I understood the the process was simply waiting for the specified duration.</br>

I learnt how to run processes in the background, identify their PIDs, and terminate them when necessary. This process helped me understand the difference between a process that is running normally and a terminal that appears inactive.

### Reflection
Today's lesson gave me an insight on how Linux runs programs and services behind the scene. I particularly enjoyed learning about process management because it showed me how much control an administrator has over running applications. Working with the sleep command was interesting, especially when I discovered how to identify, pause, resume, and terminate processes. I became familiar with monitoring system resources and checking logs, which helped me understand how administrators investigate problems and keep servers running smoothly.

<img width="1280" height="800" alt="day 4" src="https://github.com/user-attachments/assets/087aecee-1fea-49b3-9137-71dcf864af10" />
<img width="1280" height="800" alt="day 4 5" src="https://github.com/user-attachments/assets/53da5ed5-853c-469f-98a8-52e01d4e8adf" />
<img width="1280" height="800" alt="day 4 4" src="https://github.com/user-attachments/assets/78dcba25-fdee-4c5d-b17f-adf8e697735b" />
<img width="1280" height="800" alt="day 4 2" src="https://github.com/user-attachments/assets/3f15ff8a-eef0-4abc-84df-02b8067669d7" />
<img width="1280" height="800" alt="day 4 1" src="https://github.com/user-attachments/assets/4e538ba3-26ad-4d27-8091-73d434abef57" />



 










