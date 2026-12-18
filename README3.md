# Linux Learning Journal

## Day 2 - Users, Groups & Permissions

### Objective
Understand Linux user administration and access control.

### Commands Learnt
- id
- sudo
- adduser
- groupadd
- usermod
- chmod
- chown

### Concepts Learnt

- root user
- standard user
- groups
- File ownership
- Permissions
- rwx model

#### Permission Example

```bash
-rwxrw-r--
```

Linux uses permissions like the one showed in the example to control who can access and modify files.

Explanation:

**Owner**

- read 
- write
- execute
           
**Group**

- read
- write
- no execute

**Others**

- read
- no write
- no execute

The execute permission (x) allows a file to run as a program or script.
Permissions can be modified using the `chmod` command and ownership can be changed using the `chown` command.

#### Numeric Permissions
```bash
read (r) = 4
write (w) = 2
execute (e) = 1
```

These numbers are added together to create Permission sets.
```bash
rwx = 7 (4+2+1)
rw- = 6(4+2)
r-x = 5 (4+1)
```

A common exampe is:
```bash
chmod 755 filename
```
Which gives:

Owner: rwx (7) Group: r-x (5) Others: r-x (5)

Another example:
```bash
chmod 700 filename
```
Which gives: 

Owner: rwx (7) Group: --- (0) Others: --- (0)

Meaning only the Owner can acccess or modify the file.

### Practical Exercises
- Created testuser
- Created a group
- Added user to group
- Modified file permissions
- Changed file ownership

### Reflection

Today I explored how Linux manages access to files through users, groups, and permissions. The permissions strings looked confusing at first, but once I broke them down to read, write, and execute permissions, it all made sense. Learnig how the numerical values related to permissions made it much easier to understand and modify access rights using `chmod`. The lesson showed me how much of Linux security depends on proper permission management, and it gave me a better appreciation of what administrators do on a daily basis.

<img width="1281" height="795" alt="Day2 4" src="https://github.com/user-attachments/assets/25ccc6a2-6128-48c3-b498-b5633a63189f" />
<img width="1280" height="800" alt="day2" src="https://github.com/user-attachments/assets/384fbc4a-b709-4c88-90d4-3661e5609615" />
<img width="1280" height="800" alt="day2 3" src="https://github.com/user-attachments/assets/2ecce918-6e87-44b0-a590-e4e5c7e41ed0" />
<img width="1280" height="800" alt="day2 2" src="https://github.com/user-attachments/assets/8702f593-9e9e-4897-8920-5dfe1fe9372d" />
<img width="1280" height="800" alt="day2 1" src="https://github.com/user-attachments/assets/1e55b687-cc1e-4520-ab80-b0ae9d638d52" />

 






