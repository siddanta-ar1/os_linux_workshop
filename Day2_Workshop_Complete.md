# Operating Systems & Practical Linux Mastery
## DAY 2 — COMPLETE WORKSHOP PACKAGE
### "Taking Control — Permissions, Packages, Processes & Networking"

---

> **Workshop Series:** Operating Systems and Practical Linux Mastery
> **Day:** 2 of 3
> **Duration:** 2 Hours
> **Level:** Beginner → Intermediate (Day 1 Complete)
> **Instructor Package Version:** 1.0

---

---

# SECTION 1 — DAY 2 OVERVIEW

---

## Day Title
**"Taking Control — Permissions, Packages, Processes & Networking"**

## Day Tagline
*"Yesterday you learned to speak Linux. Today you learn to own it."*

---

## Learning Objectives

By the end of Day 2, every student will be able to:

1. Explain how Linux manages multiple users and why it matters for security
2. Understand the root user, sudo, and the principle of least privilege
3. Read and interpret any Linux file permission string fluently
4. Change file permissions using both symbolic and numeric notation
5. Install, remove, update, and search for software using `apt`
6. Understand what a package repository is and how software gets to your system
7. List, monitor, and terminate Linux processes confidently
8. Read system resource usage using `top` and `htop`
9. Check network connectivity and basic network configuration
10. Complete a full sysadmin mini-lab covering all Day 2 skills

---

## Expected Outcomes

| What Students Walk In With | What Students Walk Out With |
|---|---|
| Basic navigation and file skills | Full permission understanding and control |
| No concept of multi-user security | Clear mental model of Linux security model |
| Manual software installation habits | Package manager fluency |
| No visibility into running processes | Ability to monitor and control any process |
| No network awareness | Basic connectivity checking and configuration |
| Thinking like a user | Beginning to think like a sysadmin |

---

## Required Setup

```
PRE-DAY 2 CHECKLIST:
  ✓ Ubuntu VM from Day 1 is running and accessible
  ✓ Terminal is open and working
  ✓ Internet connectivity inside VM (ping google.com works)
  ✓ Student knows their username and password
  ✓ htop not yet installed (we install it live as a demo)

VERIFY BEFORE CLASS:
  student@linux:~$ whoami
  student
  student@linux:~$ ping -c 2 google.com
  (should show 2 replies, not timeout)
```

---

## Teaching Philosophy for Day 2

Day 2 builds on Day 1's foundation in four ways:

**1. From Observer to Operator**
Day 1 students navigated and read the system. Day 2 students *change* the system — adding users, modifying permissions, installing software. This shift from read-only to read-write is the psychological key of Day 2.

**2. Security Thinking from Day One**
Every permissions concept is taught through the lens of *why it protects you*, not just *how it works*. Security mindset starts here — not in some advanced course later.

**3. The Sysadmin Workflow Loop**
Teach the pattern: observe → decide → act → verify. Every exercise follows this structure. This is the real engineering workflow.

**4. Real Software, Real Systems**
Students install actual developer tools (htop, git, tree, curl). They're not running toy exercises — they're doing real system administration.

---

---

# SECTION 2 — COMPLETE 2-HOUR TIMELINE

---

```
TOTAL TIME: 120 minutes
PATTERN: Concept → Analogy → Demo → Practice → Verify
```

---

### 00:00 – 00:08 | OPENING: Day 1 Warm-Up

**Topic:** Recap + terminal warm-up exercise
**Duration:** 8 minutes
**Teaching Approach:** Live terminal quiz, fast-paced

**What to Do:**
- Quick 5-question terminal warm-up (students type live)
- Review the Day 1 command quick-reference card
- Drop the Day 2 teaser: *"By the end of today, you'll understand exactly why some commands need `sudo` and others don't — and that understanding will make you dangerous in a good way."*

**Expected State:** Students warmed up, fingers on keyboards.

---

### 00:08 – 00:30 | MODULE 1: Users and Groups

**Topic:** Multi-user systems, root, sudo, user management
**Duration:** 22 minutes
**Teaching Approach:** Office building analogy → commands → live demo

**Sub-sections:**
- 00:08–00:14 → Multi-user concept, root user, why it exists
- 00:14–00:20 → sudo explained — borrowing power safely
- 00:20–00:30 → User commands: whoami, id, groups, useradd, userdel

**Demo:** Create a test user, switch to it, observe limited access, delete it.
**Expected Understanding:** Students understand the security model behind user separation.

---

### 00:30 – 01:00 | MODULE 2: File Permissions

**Topic:** rwx, owner/group/others, chmod, chown
**Duration:** 30 minutes
**Teaching Approach:** Lock-and-key analogy → permission string decoder → live exercises

**Sub-sections:**
- 00:30–00:38 → The permission model (3 players, 3 actions)
- 00:38–00:46 → Reading `ls -l` output — decode every character
- 00:46–00:53 → chmod symbolic and numeric
- 00:53–01:00 → chown + real-world permission scenarios

**Demo:** Create a script, make it executable, break permissions, fix them.
**Expected Understanding:** Students can read and set any permission string.

---

### 01:00 – 01:15 | MODULE 3: Package Management

**Topic:** apt, repositories, installing software
**Duration:** 15 minutes
**Teaching Approach:** App store analogy → live installs

**Sub-sections:**
- 01:00–01:05 → What package managers are and why they exist
- 01:05–01:15 → apt commands live demo (update, install htop, search, remove)

**Demo:** Install htop live. Show before/after.
**Expected Understanding:** Students can manage software confidently.

---

### 01:15 – 01:35 | MODULE 4: Processes and Monitoring

**Topic:** ps, top, htop, kill, jobs
**Duration:** 20 minutes
**Teaching Approach:** City traffic analogy → live monitoring session

**Sub-sections:**
- 01:15–01:20 → Process model recap and expansion
- 01:20–01:30 → Monitoring tools: ps, top, htop
- 01:30–01:35 → Controlling processes: kill, pkill, jobs

**Demo:** Launch a background process, find its PID, kill it, verify death.
**Expected Understanding:** Students own their running system.

---

### 01:35 – 01:48 | MODULE 5: Basic Networking

**Topic:** ping, ip addr, hostname, curl, wget
**Duration:** 13 minutes
**Teaching Approach:** Postal system analogy → live demo

**Demo:** Check IP, ping google, curl a URL, download a file.
**Expected Understanding:** Students can verify and test connectivity.

---

### 01:48 – 02:10 | MODULE 6: Sysadmin Mini Lab

**Topic:** Integrated practical exercise
**Duration:** 22 minutes
**Teaching Approach:** Guided independent practice

**Lab:** "System Administration Day One" — create users, set permissions, install a package, monitor system, test network.

---

### 02:10 – 02:20 | CLOSING: Recap + Day 3 Preview

**Topic:** Summary, homework, Day 3 preview
**Duration:** 10 minutes

---

---

# SECTION 3 — RECAP OF DAY 1

---

## 3.1 Quick Conceptual Refresher

Start with these rapid-fire questions — cold call students:

```
DAY 1 CONCEPT CHECK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Q: What does the kernel do?
  A: Manages hardware, memory, processes — the privileged core of the OS

  Q: What is the difference between a program and a process?
  A: Program = code on disk. Process = program loaded into RAM and running.

  Q: What does ~ mean?
  A: Your home directory (e.g., /home/student)

  Q: What is the difference between / and ~?
  A: / is the root of the entire filesystem. ~ is your home folder inside it.

  Q: What does ls -la show that ls doesn't?
  A: Hidden files (starting with .) and full detail (permissions, owner, size, date)

  Q: What is an absolute path?
  A: A path starting from / that works from anywhere (e.g., /home/student/docs)

  Q: What is a relative path?
  A: A path relative to your current location (e.g., ./docs or ../other)
```

---

## 3.2 Warm-Up Terminal Exercises

Students run these live — gives fingers a warm-up and confirms Day 1 knowledge:

```bash
# Exercise 1: Navigation circuit
cd ~
pwd                         # Where are you?
ls -la                      # What do you see including hidden files?
cd /etc
pwd                         # Confirm you moved
ls | head -10               # List first 10 items in /etc
cd ~                        # Return home

# Exercise 2: File creation review
mkdir day2_practice
cd day2_practice
touch warmup.txt
echo "Day 2 starts now" > warmup.txt
cat warmup.txt              # Verify content
ls -la                      # Notice the file details — we'll decode those today

# Exercise 3: Spot the mystery
ls -la ~/day2_practice/
```

**Instructor moment:** Point to the output of `ls -la` and say:
*"See this string at the beginning: `-rw-r--r--`? By the time we're done with Module 2, you'll read that as fluently as English. Let's start there — but first, we need to understand WHO these permissions are for."*

---

---

# SECTION 4 — USERS AND GROUPS IN LINUX

---

## 4.1 Why Multi-User Systems Exist

### The Office Building Analogy

Imagine a large company office building.

The building has:
- **Many employees** — each with their own desk, files, and space
- **Different access levels** — a junior intern can't access the CEO's files
- **Security guards** — they don't let anyone go anywhere they want
- **A building manager** — has a master key to everything, everywhere
- **Keycards** — every door knows who's allowed through

Your Linux system works **exactly** like this building.

```
THE LINUX SECURITY BUILDING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  OFFICE BUILDING              LINUX SYSTEM
  ─────────────────────────    ─────────────────────────────
  Building                 →   The computer / server
  Employees                →   User accounts
  CEO / Building manager   →   root (superuser)
  Junior employees         →   Regular users
  Departments              →   Groups
  Keycard access           →   File permissions
  Security desk            →   Linux permission checks
  Employee ID              →   UID (User ID number)
  Department ID            →   GID (Group ID number)
  Private office           →   Home directory (/home/username)
  Shared conference room   →   Group-readable directories
  Server room (locked)     →   /root, /etc, /boot directories
```

**Why does this matter?**

On a single-person laptop, it seems unnecessary. But consider:
- A web server with 50 developers — user A shouldn't touch user B's files
- A production server — your web app shouldn't be able to delete system files
- Your own machine — a compromised app shouldn't own your whole system

The multi-user security model protects you even when you're alone. It's your second line of defense when something goes wrong.

---

## 4.2 The Root User — The Master Key Holder

```
WHO IS ROOT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  root is the superuser account in every Linux system.
  UID (User ID) = 0 — the kernel gives special treatment to UID 0.

  root CAN:
    ✓ Read, write, delete any file on the system
    ✓ Change ownership of any file
    ✓ Install and remove software system-wide
    ✓ Create and delete user accounts
    ✓ Start and stop system services
    ✓ Change network configuration
    ✓ Mount and unmount storage devices
    ✓ Kill any process
    ✓ Bypass all file permission checks

  root CANNOT:
    ✗ Be stopped by permissions — root is above them
    ✗ Be "denied" by the OS (it IS the OS, effectively)

  THE DANGER:
  With root, one typo can delete the entire system.
    rm -rf /  → destroys everything
    chmod 777 / → breaks all security
  Root is power with zero safety net.

  THE RULE:
  Never use root directly for daily work.
  Use a regular account + sudo for specific tasks.
  This is called the Principle of Least Privilege.
```

**The Principle of Least Privilege:**
> *"Every user, program, and system should operate with the minimum level of access required to do their job — and nothing more."*

This principle is foundational to Linux security. It limits the blast radius when something goes wrong.

---

## 4.3 sudo — Borrowing Root's Power

### The Analogy

You're an employee. The server room is locked. Only the building manager (root) has the master key.

But instead of making you find the manager for every little thing — the manager has given you a **temporary authorization card**. When you need server room access, you swipe your card, the system logs that YOU accessed it, and you're in. For that specific task only.

That authorization card is `sudo`.

```
HOW sudo WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  sudo = "Substitute User DO" or "Super User DO"

  Without sudo:
    student runs command → runs as student → limited access

  With sudo:
    student runs sudo command → system checks /etc/sudoers →
    student is authorized → runs command as root →
    action is logged in /var/log/auth.log

  KEY PROPERTIES:
  ✓ Requires YOUR password (not root's password)
  ✓ Authorization lasts ~15 minutes before asking again
  ✓ Every sudo action is logged (accountability)
  ✓ sudo is per-command, not a persistent session
  ✓ You must be in the "sudo" group to use it

  COMPARISON:
  su root    → Become root entirely (dangerous, no log per-command)
  sudo cmd   → Run ONE command as root (safe, logged, temporary)
```

---

## 4.4 User Management Commands

---

### Command: `whoami`

**What it does:** Tells you which user you currently are.

**Why it exists:** In a multi-user system, especially after switching users or connecting via SSH, you can lose track. `whoami` is your identity check.

**Syntax:**
```bash
whoami
```

**Example:**
```bash
student@linux:~$ whoami
student

# After sudo -i (switching to root shell):
root@linux:~# whoami
root
```

**Beginner Mistake:** Forgetting to check who you are before running dangerous commands. Always `whoami` before `sudo` operations on critical systems.

**Memory Trick:** It literally asks "who am I?" — the most human command in Linux.

---

### Command: `id`

**What it does:** Shows your user ID (UID), group ID (GID), and all groups you belong to.

**Why it exists:** Permissions in Linux are based on numeric UIDs and GIDs — not just names. `id` shows you the actual numbers the kernel uses.

**Syntax:**
```bash
id [username]
```

**Examples:**
```bash
student@linux:~$ id
uid=1000(student) gid=1000(student) groups=1000(student),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev)

# Check another user
id root
uid=0(root) gid=0(root) groups=0(root)
```

**Reading the output:**
```
uid=1000(student)     → Your User ID is 1000, your username is "student"
gid=1000(student)     → Your primary Group ID is 1000
groups=...            → ALL groups you belong to
27(sudo)              → You're in the sudo group → you CAN use sudo
```

**Why UID 1000?**
- UIDs 0-999 are reserved for system users and services
- The first regular human user always starts at 1000
- Each new user increments: 1001, 1002, etc.

**Memory Trick:** `id` = "Identify me — show my entire identity."

---

### Command: `groups`

**What it does:** Lists all the groups your current user belongs to.

**Syntax:**
```bash
groups [username]
```

**Examples:**
```bash
student@linux:~$ groups
student adm cdrom sudo dip plugdev

# Check groups for another user
groups root
root : root
```

**Why groups matter:**
Groups are how Linux manages shared access. If 5 developers need to write to the same project folder, you add them all to a `developers` group and give that group write permission on the folder.

---

### Command: `passwd`

**What it does:** Changes a user's password.

**Syntax:**
```bash
passwd              # Change YOUR OWN password
sudo passwd bob     # Change bob's password (requires root)
```

**Example:**
```bash
student@linux:~$ passwd
Changing password for student.
Current password: [type current password]
New password: [type new password]
Retype new password: [confirm]
passwd: password updated successfully
```

**Beginner Mistake:** Running `sudo passwd` with no username — this changes root's password, not yours. Always specify the username when using sudo.

**Memory Trick:** `passwd` = "PASSword." It's that direct.

---

### Command: `sudo`

**What it does:** Runs a command with root (superuser) privileges.

**Syntax:**
```bash
sudo command
sudo -i              # Open an interactive root shell (careful!)
sudo -l              # List what sudo commands you're allowed to run
sudo -u username cmd # Run command as a specific user (not necessarily root)
```

**Examples:**
```bash
# Install software (requires root)
sudo apt install htop

# Edit a system file
sudo nano /etc/hostname

# See what sudo can do
sudo -l

# Check who last used sudo
sudo cat /var/log/auth.log | grep sudo | tail -10
```

**The sudo workflow:**
```
You type: sudo apt install nginx
System checks: Is "student" in /etc/sudoers or "sudo" group? YES
System asks: Enter password for student: ****
System runs: apt install nginx as root
System logs: May 18 10:23:14 linux sudo: student ran apt install nginx
Done.
```

**CRITICAL WARNING:**
```
The most dangerous commands you can run with sudo:
  sudo rm -rf /              → Destroys entire filesystem
  sudo chmod -R 777 /        → Removes all security from everything
  sudo dd if=/dev/zero of=/dev/sda  → Wipes hard drive

These will execute instantly with NO confirmation.
sudo is a loaded weapon. Aim before firing.
```

**Memory Trick:** `sudo` = "Super User, DO this for me." The magic word that elevates power.

---

### Command: `useradd` / `adduser`

**What it does:** Creates a new user account.

**Why two versions?**
- `useradd` — low-level command, minimal setup, available on all Unix systems
- `adduser` — friendly interactive wrapper, Ubuntu-specific, does more automatically

**Syntax:**
```bash
sudo useradd -m -s /bin/bash username    # Low-level, manual
sudo adduser username                     # Interactive, friendlier
```

**Examples:**
```bash
# Create user "alice" interactively (recommended for beginners)
sudo adduser alice
# It will ask for password and optional details

# Create user manually with options
sudo useradd -m -s /bin/bash -c "Alice Developer" alice
# -m = create home directory
# -s /bin/bash = use bash as default shell
# -c = comment/description

# Add user to the sudo group (grant admin privileges)
sudo usermod -aG sudo alice
# -a = append (don't remove existing groups)
# -G = supplementary groups
```

**Verify the user was created:**
```bash
id alice
cat /etc/passwd | grep alice
ls /home/
```

**Beginner Mistake:** Using `useradd` without `-m` — the home directory isn't created. The user exists but has no home folder.

---

### Command: `userdel`

**What it does:** Deletes a user account.

**Syntax:**
```bash
sudo userdel username          # Delete user, keep home directory
sudo userdel -r username       # Delete user AND their home directory
```

**Examples:**
```bash
# Remove user alice but keep her files
sudo userdel alice

# Remove alice and completely wipe her home directory
sudo userdel -r alice

# Verify deletion
id alice   # Should show: "no such user"
ls /home/  # alice's folder gone if -r was used
```

**Beginner Mistake:** Forgetting `-r` when you want a clean removal, or using `-r` when you want to preserve the user's files for backup.

---

## 4.5 The /etc/passwd File — Where Users Live

```bash
# Every user on the system is listed here
cat /etc/passwd | head -5
```

```
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
student:x:1000:1000:Student User:/home/student:/bin/bash

FIELD BREAKDOWN (colon-separated):
  username : password_placeholder : UID : GID : description : home_dir : shell

  username  → Login name
  x         → Password stored in /etc/shadow (encrypted, not here)
  UID       → User ID number
  GID       → Primary group ID
  description → Full name or comment
  home_dir  → Home directory path
  shell     → Default shell (/bin/bash, /usr/sbin/nologin for system accounts)
```

**Why `/usr/sbin/nologin`?**
System service accounts (daemon, www-data, nobody) don't need interactive logins. Setting their shell to `nologin` prevents anyone from logging in as them — a security measure.

---

---

# SECTION 5 — FILE PERMISSIONS

---

## 5.1 Why Permissions Exist

### The Filing Cabinet Analogy

Imagine an office with a large filing cabinet containing:
- Private HR records (only HR can read)
- Public policy documents (everyone can read)
- Financial reports (accountants can edit, others read-only)
- Software installation scripts (IT can run, others can't touch)

Without a permission system, any employee could read payroll records, accidentally overwrite legal documents, or run scripts they don't understand.

**Linux file permissions are that filing cabinet's lock system** — applied to every single file and directory on the system, automatically, always.

---

## 5.2 The Permission Model — Three Players, Three Actions

```
THE 3 × 3 PERMISSION MATRIX
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  THREE PLAYERS:
  ┌─────────────┬──────────────────────────────────────────┐
  │ Owner (u)   │ The user who created/owns the file        │
  │ Group (g)   │ Members of the file's assigned group      │
  │ Others (o)  │ Everyone else on the system               │
  └─────────────┴──────────────────────────────────────────┘

  THREE ACTIONS:
  ┌─────────────┬──────────────────────────────────────────┐
  │ Read    (r) │ View the file's content                   │
  │             │ For directories: list contents with ls    │
  │ Write   (w) │ Modify the file's content                 │
  │             │ For directories: create/delete files in it│
  │ Execute (x) │ Run the file as a program/script          │
  │             │ For directories: enter with cd            │
  └─────────────┴──────────────────────────────────────────┘

  FOR EVERY FILE: Each player gets their own r, w, x settings.
  That's 9 permission bits total.
```

---

## 5.3 Reading `ls -l` Output — Decoding the Matrix

Run `ls -la` in any directory and you'll see output like:

```bash
student@linux:~$ ls -la
total 48
drwxr-xr-x 6 student student 4096 May 18 10:00 .
drwxr-xr-x 3 root    root    4096 May 18 09:00 ..
-rw-r--r-- 1 student student  220 May 18 09:00 .bash_logout
-rw-r--r-- 1 student student 3526 May 18 09:00 .bashrc
drwxr-xr-x 2 student student 4096 May 18 10:00 Documents
-rwxr-xr-- 1 student devs     512 May 18 10:05 deploy.sh
```

**Decoding every character:**

```
PERMISSION STRING ANATOMY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  -  rwx  r-x  r--
  │   │    │    │
  │   │    │    └── Others: can Read only
  │   │    └─────── Group: can Read + eXecute
  │   └──────────── Owner: can Read + Write + eXecute
  └──────────────── File type:
                      -  = regular file
                      d  = directory
                      l  = symbolic link
                      b  = block device (hard drives)
                      c  = character device (terminals)

  FULL EXAMPLE: drwxr-xr-x 2 student student 4096 May 18 Documents
                │││││││││││ │ │       │       │    │        │
                │└┤└┤└┤└┤└┤ │ │       │       │    │        └ filename
                │ │ │ │ │ │ │ │       │       │    └ date modified
                │ │ │ │ │ │ │ │       │       └ size in bytes
                │ │ │ │ │ │ │ │       └ group owner
                │ │ │ │ │ │ │ └ user owner
                │ │ │ │ │ │ └ hard link count
                │ │ │ │ │ └ others: eXecute
                │ │ │ │ └ others: no Write
                │ │ │ └ others: Read
                │ │ └ group: eXecute
                │ └ group: no Write
                │ group: Read
                owner: rwx (read+write+execute)
                d = directory
```

**Let's decode a few real examples:**

```
PERMISSION DECODER TABLE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  String        Owner     Group     Others    Meaning
  ────────────  ────────  ────────  ────────  ──────────────────────────────
  -rw-r--r--   rw-       r--       r--       Regular file: owner edits,
                                              everyone else reads (common)
                                              e.g., .bashrc, text files

  -rwxr-xr-x   rwx       r-x       r-x       Executable: owner full control,
                                              everyone can run it
                                              e.g., /bin/ls, /bin/bash

  drwxr-xr-x   rwx       r-x       r-x       Directory: owner manages,
                                              everyone can enter and list
                                              e.g., /home, /usr

  drwx------   rwx       ---       ---        Private directory: ONLY owner
                                              e.g., /home/student (your home!)

  -rwx------   rwx       ---       ---        Private executable: only owner
                                              runs (personal scripts)

  -rw-rw-r--   rw-       rw-       r--        Shared editable file: owner
                                              and group can edit
                                              others read-only

  ----------   ---       ---       ---        No access to anyone (rare, used
                                              for placeholder locked files)
```

---

## 5.4 Numeric (Octal) Permission Notation

Beyond the symbolic `rwx` notation, Linux uses numbers. Each permission has a numeric value:

```
PERMISSION NUMERIC VALUES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  r = 4   (binary 100)
  w = 2   (binary 010)
  x = 1   (binary 001)
  - = 0   (no permission)

  COMBINATIONS:
  rwx = 4+2+1 = 7   (full access)
  rw- = 4+2+0 = 6   (read and write)
  r-x = 4+0+1 = 5   (read and execute)
  r-- = 4+0+0 = 4   (read only)
  -wx = 0+2+1 = 3   (write and execute — rare)
  -w- = 0+2+0 = 2   (write only — rare)
  --x = 0+0+1 = 1   (execute only — rare)
  --- = 0+0+0 = 0   (no permissions)

  THREE DIGITS = Owner + Group + Others
  755  →  rwxr-xr-x  →  Owner:full, Group:read+exec, Others:read+exec
  644  →  rw-r--r--  →  Owner:read+write, Group:read, Others:read
  700  →  rwx------  →  Owner:full, Group:none, Others:none
  777  →  rwxrwxrwx  →  Everyone:full (DANGEROUS — avoid in production)
  600  →  rw-------  →  Owner:read+write only, nobody else
  400  →  r--------  →  Owner:read only (like SSH private keys)
```

**The Common Patterns — Memorize These:**

```
COMMON PERMISSION NUMBERS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  755  →  Standard for directories and public executables
  644  →  Standard for regular files (docs, configs, scripts you don't run)
  600  →  Private files (SSH keys, sensitive configs)
  700  →  Private directory (only you)
  755  →  Public executable (anyone can run, only you can modify)
  777  →  "Open to everyone" — ALMOST NEVER USE THIS
  400  →  Read-only by owner only (SSH private key MUST be this)
  664  →  Owner+Group write, others read (team project files)
```

---

## 5.5 `chmod` — Change File Mode

**What it does:** Changes the permissions on a file or directory.

**Why it exists:** To control who can do what with your files — the core of Linux access control.

**Syntax:**
```bash
chmod [mode] file
chmod -R [mode] directory    # Recursive — applies to all contents
```

### Symbolic Mode (human-readable):

```
SYMBOLIC MODE SYNTAX:
  WHO + ACTION + PERMISSION

  WHO:
    u = user (owner)
    g = group
    o = others
    a = all (u + g + o)

  ACTION:
    + = add permission
    - = remove permission
    = = set exactly (replace)

  PERMISSION:
    r, w, x
```

**Symbolic Examples:**
```bash
# Make a script executable by the owner
chmod u+x script.sh

# Remove write permission from group and others
chmod go-w sensitive.txt

# Give everyone read permission
chmod a+r public_file.txt

# Set owner to rwx, group to rx, others to nothing
chmod u=rwx,g=rx,o= myfile.sh

# Remove execute from everyone
chmod a-x document.txt
```

### Numeric Mode (faster in practice):

```bash
# Standard file: owner read/write, others read-only
chmod 644 README.md

# Executable script: owner full, others execute only
chmod 755 deploy.sh

# Private config: only owner can read/write
chmod 600 ~/.ssh/id_rsa

# Private directory: only owner can enter
chmod 700 ~/.ssh/

# Team project: owner+group read/write, others read
chmod 664 project_file.py

# Recursive: set all files in dir to 644
chmod -R 644 ./documents/
```

**Practical Demo Sequence:**
```bash
# Create a test script
echo '#!/bin/bash
echo "Script running as: $(whoami)"' > test_script.sh

# Try to run it — fails
./test_script.sh
# Output: bash: ./test_script.sh: Permission denied

# Check current permissions
ls -la test_script.sh
# Output: -rw-r--r-- 1 student student 47 May 18 test_script.sh

# Add execute permission
chmod +x test_script.sh
ls -la test_script.sh
# Output: -rwxr-xr-x 1 student student 47 May 18 test_script.sh

# Now run it
./test_script.sh
# Output: Script running as: student
```

**Beginner Mistake:** Using `chmod 777` thinking "this solves all permission problems." It does solve it — by removing ALL security. Use it for debugging only, never leave it in place.

**Memory Trick:** Think of `chmod` as a dial with 3 rings (owner/group/others) and 3 switches per ring (rwx). You're setting the dial.

---

## 5.6 `chown` — Change Ownership

**What it does:** Changes who owns a file (the user and/or group assigned to it).

**Why it exists:** Permissions are meaningless unless tied to the right owner. When you create files as root, they're owned by root. A regular user can't edit them. `chown` reassigns ownership.

**Syntax:**
```bash
sudo chown user file
sudo chown user:group file
sudo chown :group file           # Change group only
sudo chown -R user:group dir/    # Recursive
```

**Examples:**
```bash
# Check current ownership
ls -la config.txt
# -rw-r--r-- 1 root root 512 May 18 config.txt

# Give it to student
sudo chown student config.txt
ls -la config.txt
# -rw-r--r-- 1 student root 512 May 18 config.txt

# Give to student and change group to developers
sudo chown student:developers config.txt

# Give entire project directory to alice
sudo chown -R alice:alice /home/alice/project/

# Give webserver ownership of web files
sudo chown -R www-data:www-data /var/www/html/
```

**Real-world scenario:**
```
Problem: You downloaded a file as root. Now as a regular user you can't edit it.

$ ls -la downloaded.conf
-rw-r--r-- 1 root root 2048 May 18 downloaded.conf

$ nano downloaded.conf
# Error: Permission denied

Solution:
$ sudo chown student:student downloaded.conf
$ ls -la downloaded.conf
-rw-r--r-- 1 student student 2048 May 18 downloaded.conf
$ nano downloaded.conf  # Now works!
```

**Memory Trick:** `chown` = "CHange OWNer." Own what you work on.

---

## 5.7 Permission Scenarios — Test Your Understanding

```
SCENARIO CHALLENGE — Read each line of ls -l and answer:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  -rw-r--r-- 1 alice devs  secret.txt

  Q1: Can alice edit this file?      YES (owner has rw-)
  Q2: Can a devs group member edit?  NO  (group has r-- only)
  Q3: Can bob (not in devs) read it? YES (others have r--)
  Q4: Can anyone execute it?         NO  (no x anywhere)
  Q5: What chmod number is this?     644

  ─────────────────────────────────────────────────────────

  drwx--x--x 2 bob  ops  /opt/secret/

  Q1: Can bob list contents with ls?  YES (owner: rwx)
  Q2: Can an ops member list it?      NO  (group: --x, no r)
  Q3: Can ops member cd into it?      YES (group: --x, has x)
  Q4: Can others cd into it?          YES (others: --x)
  Q5: What chmod number is this?      711

  NOTE: --x on a directory = can enter but NOT list contents
  This is used to give access to a specific file without
  revealing what else is in the directory!
```

---

---

# SECTION 6 — PACKAGE MANAGEMENT

---

## 6.1 What Is a Package Manager?

### The App Store Analogy

On your phone, you don't download apps from random websites. You go to the App Store or Google Play. Why?

- Software is vetted and trusted
- Updates happen automatically
- One tap to install, one tap to remove
- The store handles dependencies (your app needs X library? The store installs it too)

**Linux package managers are this concept — but more powerful, more transparent, and older by decades.**

```
PACKAGE MANAGER CONCEPTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  PACKAGE:
    A compressed bundle containing:
    - Software binaries (the actual program)
    - Configuration files
    - Documentation
    - Metadata (name, version, dependencies, description)
    - Install/uninstall scripts

  REPOSITORY (repo):
    A server hosting thousands of packages.
    Ubuntu maintains official repos at archive.ubuntu.com
    Community and third-party repos can be added.
    Think: the App Store's catalog, but as a URL.

  DEPENDENCY:
    Software A requires software B to work.
    Without B, A fails. The package manager resolves this.
    Install nginx → automatically installs openssl, zlib, etc.
    No manual hunting for libraries.

  PACKAGE DATABASE:
    Local record of everything installed and available.
    Lives in /var/lib/apt/
    Must be updated regularly to see new packages.

  THE WORKFLOW:
  Update package list → Search for package →
  Install (resolves deps automatically) → Use → Update/Remove
```

---

## 6.2 apt — Advanced Package Tool

Ubuntu uses `apt` (and its lower-level cousin `apt-get`). Modern Ubuntu: use `apt` for everything interactive.

---

### `apt update`

**What it does:** Downloads the latest package lists from repositories. Does NOT install or upgrade anything.

**Why it exists:** Your local package database can become stale. `apt update` refreshes it so you see current versions and new packages.

**Syntax:**
```bash
sudo apt update
```

**Output:**
```
Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://archive.ubuntu.com/ubuntu noble-updates InRelease [126 kB]
Get:3 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
Fetched 362 kB in 1s (362 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
24 packages can be upgraded. Run 'apt list --upgradable' to see them.
```

**When to run:** Before any install operation. Before any upgrade. It's like refreshing the App Store catalog before searching.

**Beginner Mistake:** Running `apt install something` without first running `apt update` — you might get an outdated version or "package not found" for newly added packages.

**Memory Trick:** `apt update` = "Update my shopping catalog." It doesn't buy anything.

---

### `apt upgrade`

**What it does:** Upgrades all installed packages to their latest versions.

**Syntax:**
```bash
sudo apt upgrade            # Upgrade packages (won't remove any)
sudo apt full-upgrade       # Upgrade + remove obsolete packages if needed
```

**Example:**
```bash
sudo apt update && sudo apt upgrade -y
# -y = yes to all prompts (use carefully in production)
```

**Memory Trick:** `apt upgrade` = "Upgrade what I already have." Runs AFTER update.

**The `&&` operator:** Runs the second command only if the first succeeds. Critical for safe scripting. We cover this Day 3.

---

### `apt install`

**What it does:** Downloads and installs a package and all its dependencies.

**Syntax:**
```bash
sudo apt install package_name
sudo apt install pkg1 pkg2 pkg3    # Install multiple at once
sudo apt install -y package        # Skip confirmation prompt
```

**Live Demo — Installing htop:**
```bash
# Before: htop doesn't exist
htop
# Command 'htop' not found

# Install it
sudo apt install htop
# Reading package lists... Done
# Building dependency tree... Done
# The following NEW packages will be installed:
#   htop
# 0 upgraded, 1 newly installed, 0 to remove and 24 not upgraded.
# Need to get 157 kB of archives.
# After this operation, 459 kB of additional disk space will be used.
# Do you want to continue? [Y/n] Y

# After: runs immediately
htop
```

**Useful packages to install during this session:**
```bash
sudo apt install -y htop tree curl wget git net-tools
```

---

### `apt remove` and `apt purge`

**What it does:**
- `remove` — uninstalls the package, keeps config files
- `purge` — uninstalls AND deletes all config files (clean removal)

**Syntax:**
```bash
sudo apt remove package_name
sudo apt purge package_name    # Complete removal including configs
sudo apt autoremove            # Remove packages no longer needed by anything
```

**Example:**
```bash
# Remove htop but keep configs
sudo apt remove htop

# Remove htop completely
sudo apt purge htop

# Clean up orphaned dependencies
sudo apt autoremove
```

---

### `apt search`

**What it does:** Searches the package database for packages matching a keyword.

**Syntax:**
```bash
apt search keyword
```

**Example:**
```bash
apt search "text editor"
# Outputs list of text editor packages with descriptions

apt search python3
# Shows all python3-related packages
```

---

### `apt show`

**What it does:** Shows detailed information about a specific package.

**Syntax:**
```bash
apt show package_name
```

**Example:**
```bash
apt show htop
# Package: htop
# Version: 3.2.2-1
# Depends: libc6, libncursesw6, libnl-3-200, libnl-genl-3-200
# Description: interactive processes viewer
# ...
```

---

### `apt list --installed`

**What it does:** Lists all currently installed packages.

```bash
apt list --installed
apt list --installed | grep python   # Filter for python packages
apt list --upgradable                # List packages with available updates
```

---

## 6.3 Package Management Safety Habits

```
SAFE PACKAGE MANAGEMENT RULES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  1. Always run apt update before install
     (stale database = wrong versions or "not found" errors)

  2. Review what apt says before confirming
     ("The following packages will be REMOVED" — read this!)

  3. Use apt purge for clean uninstalls
     (leftover configs cause confusion later)

  4. Run apt autoremove after removing software
     (dependency orphans accumulate, waste space)

  5. On servers: test upgrades on staging first
     (apt upgrade on production can break things)

  6. Use apt show before installing unknown packages
     (know what you're installing and what it depends on)

  7. Don't mix pip/npm/apt for the same software
     (conflicts happen — prefer one package manager per tool)
```

---

---

# SECTION 7 — PROCESSES AND SYSTEM MONITORING

---

## 7.1 The Process Model Expanded

### The City Traffic Analogy

Your computer's CPU is a highway system. Processes are the cars. The OS scheduler is the traffic management system.

```
THE PROCESS LIFECYCLE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  CREATED       READY          RUNNING        WAITING        DEAD
  ─────────     ─────────      ─────────      ─────────      ─────────
  You click →   Loaded into →  Gets CPU  →   Waiting for →  Exits,
  "Open App"    RAM, waiting   time, runs     disk/network   memory
                for CPU                       response       freed

  STATES:
  Running:   Currently executing on CPU
  Sleeping:  Waiting for something (I/O, timer, signal)
  Stopped:   Paused (Ctrl+Z)
  Zombie:    Finished but parent hasn't acknowledged yet
  (Zombie processes are harmless but indicate a coding bug)

  EVERY PROCESS HAS:
  ✓ PID    — Unique Process ID number
  ✓ PPID   — Parent Process ID (who spawned it)
  ✓ UID    — Which user owns/runs it
  ✓ CPU%   — How much CPU it's using right now
  ✓ MEM%   — How much RAM it's using
  ✓ Status — Running, sleeping, stopped, zombie
  ✓ Command — The actual program being run
```

---

## 7.2 Foreground vs Background Processes

```
FOREGROUND vs BACKGROUND
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  FOREGROUND:
    Process occupies the terminal.
    You cannot type other commands until it finishes (or you stop it).
    Example: nano, running a script that takes 10 minutes.

  BACKGROUND:
    Process runs independently of the terminal.
    You get your prompt back immediately.
    Example: a download, a long computation, a server.

  MOVING BETWEEN THEM:
  Ctrl+Z          → Suspend foreground process (moves to background, paused)
  bg              → Resume suspended process in background
  fg              → Bring background process to foreground
  command &       → Launch directly in background
  jobs            → List all background/suspended jobs in this terminal
```

**Demo sequence:**
```bash
# Launch a process in background
sleep 100 &
# [1] 12345    ← job number and PID

# See it listed
jobs
# [1]+  Running    sleep 100 &

# Bring to foreground
fg 1

# Suspend it (Ctrl+Z)
# [1]+  Stopped    sleep 100

# Resume in background
bg 1
# [1]+ sleep 100 &

# List jobs again
jobs
# [1]+  Running    sleep 100 &
```

---

## 7.3 Monitoring Commands

---

### Command: `ps`

**What it does:** Shows a snapshot of currently running processes.

**Syntax:**
```bash
ps              # Show YOUR processes in current terminal only
ps aux          # Show ALL processes from ALL users (most used form)
ps aux | grep firefox   # Find a specific process
```

**Output of `ps aux`:**
```
USER    PID  %CPU %MEM    VSZ   RSS TTY  STAT START   TIME COMMAND
root      1   0.0  0.1  22224 11264 ?    Ss   09:00   0:01 /sbin/init
student 1234  2.3  1.2 123456 24000 pts/0 S   09:05   0:03 /usr/bin/python3 app.py
student 1456  0.0  0.0   8400   900 pts/0 R+  10:00   0:00 ps aux
```

**Column decoder:**
```
USER    → Who owns the process
PID     → Process ID (unique number)
%CPU    → Percentage of CPU being used
%MEM    → Percentage of RAM being used
VSZ     → Virtual memory size (KB)
RSS     → Actual RAM used (KB)
TTY     → Terminal associated with (?=no terminal, pts/0=terminal 1)
STAT    → Process state (S=sleeping, R=running, Z=zombie, T=stopped)
START   → When it started
TIME    → Total CPU time consumed
COMMAND → The command that launched it
```

**Practical uses:**
```bash
# Find all python processes
ps aux | grep python

# Find processes by current user
ps -u student

# Show process tree (parent-child relationships)
ps auxf
# or
pstree
```

**Memory Trick:** `ps aux` — "Process Status, All Users eXtended." Always the one to remember.

---

### Command: `top`

**What it does:** Real-time, continuously updating process monitor. The live dashboard for your system.

**Syntax:**
```bash
top
```

**Inside top:**
```
top - 10:15:22 up 1:05, 1 user, load average: 0.15, 0.18, 0.12
Tasks: 178 total,   1 running, 177 sleeping,   0 stopped,   0 zombie
%Cpu(s):  2.3 us,  0.5 sy,  0.0 ni, 97.1 id,  0.0 wa,  0.1 hi,  0.0 si
MiB Mem :   7822.3 total,   4201.5 free,   2015.2 used,   1605.6 buff/cache
MiB Swap:   2048.0 total,   2048.0 free,      0.0 used.   5607.1 avail Mem

  PID USER     PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
 1234 student  20   0  512000  25000  15000 S   5.3   0.3   0:12.34 firefox
 2345 root     20   0   75000   8000   6000 S   0.3   0.1   0:01.23 systemd
```

**Reading the top header:**
```
up 1:05           → System has been running for 1 hour 5 minutes
load average:     → 0.15, 0.18, 0.12 = avg CPU load over 1, 5, 15 minutes
                  → On a 4-core system: load < 4 means not overloaded
%Cpu us:          → User space CPU usage (your apps)
%Cpu sy:          → Kernel/system CPU usage
%Cpu id:          → Idle CPU (97% idle = system very relaxed)
%Cpu wa:          → Waiting for I/O (high = disk/network bottleneck)
MiB Mem free:     → Available RAM
```

**Keyboard shortcuts inside top:**
```
q         → Quit
h         → Help
k         → Kill a process (enter PID when prompted)
M         → Sort by memory usage
P         → Sort by CPU usage (default)
u         → Filter by user (enter username)
1         → Show individual CPU cores
d         → Change update delay (default 3 seconds)
```

---

### Command: `htop`

**What it does:** A much more user-friendly, visual version of `top`. Colors, mouse support, easier process management.

**Install it first:**
```bash
sudo apt install htop
```

**Run it:**
```bash
htop
```

**Why htop over top:**
```
TOP                              HTOP
─────────────────────────────    ─────────────────────────────────────
Text-only display                Color-coded visual display
No mouse support                 Full mouse support
Harder to kill processes         F9 → Kill menu with signal options
No easy CPU graph                Visual CPU/memory bars per core
Available everywhere (built-in)  Must install (worth it)
```

**htop key controls:**
```
F2        → Setup/configuration
F3        → Search for process
F4        → Filter processes
F5        → Tree view (shows parent-child)
F6        → Sort by column
F9        → Kill process (select signal type)
F10       → Quit
```

---

### Command: `kill` and `pkill`

**What it does:**
- `kill` — sends a signal to a process by PID
- `pkill` — sends a signal to processes by name

**Why it exists:** Sometimes processes freeze, misbehave, or consume too many resources. You need to stop them.

**Syntax:**
```bash
kill PID
kill -9 PID         # Force kill (cannot be ignored)
pkill process_name
pkill -9 process_name
```

**Linux Signals:**
```
SIGNAL REFERENCE TABLE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Signal    Number    Meaning                   Can process ignore?
  ────────  ────────  ────────────────────────  ───────────────────
  SIGTERM   15        "Please terminate"        YES (graceful stop)
                      Gives process cleanup time
  SIGKILL   9         "Die immediately"         NO (force stop)
                      No cleanup, immediate end
  SIGHUP    1         "Reload config"           YES (restart/reload)
  SIGINT    2         "Interrupt" (=Ctrl+C)     YES
  SIGSTOP   19        "Pause" (=Ctrl+Z)         NO
  SIGCONT   18        "Resume"                  NO
```

**The right approach to killing processes:**
```bash
# Step 1: Try graceful termination first
kill 1234         # Sends SIGTERM (15) by default

# Step 2: Wait a few seconds, check if it's gone
ps aux | grep 1234

# Step 3: If still alive, force kill
kill -9 1234      # SIGKILL — always works

# OR use pkill by name (easier)
pkill firefox          # Sends SIGTERM to all "firefox" processes
pkill -9 firefox       # Force kill all "firefox" processes
```

**Demo — killing a frozen process:**
```bash
# Create a "stuck" process
sleep 1000 &
# [1] 5678

# Find it
ps aux | grep sleep
# student 5678  0.0  0.0   9000  500 pts/0 S 10:00 sleep 1000

# Kill it gracefully
kill 5678

# Verify it's gone
ps aux | grep sleep
# (empty output or just shows the grep itself)

# Check jobs
jobs
# [1]+  Terminated    sleep 1000
```

**Beginner Mistake:** Going straight to `kill -9` without trying `kill` first. Force killing can leave corrupted temp files or unsaved data.

**Memory Trick:** SIGTERM = polite ask. SIGKILL = no negotiation.

---

### Command: `jobs`

**What it does:** Lists the jobs (background/suspended processes) running in the current terminal session.

**Syntax:**
```bash
jobs
jobs -l    # Include PIDs
```

**Example:**
```bash
sleep 100 &    # Job 1
sleep 200 &    # Job 2
nano file.txt  # Ctrl+Z to suspend → Job 3

jobs
# [1]   Running    sleep 100 &
# [2]-  Running    sleep 200 &
# [3]+  Stopped    nano file.txt
```

---

---

# SECTION 8 — BASIC NETWORKING IN LINUX

---

## 8.1 Networking Concepts First

### The Postal System Analogy

```
NETWORKING = DIGITAL POSTAL SYSTEM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  POSTAL SYSTEM              COMPUTER NETWORK
  ─────────────────────────  ─────────────────────────────
  Your home address      →   IP address (e.g., 192.168.1.50)
  The sender's address   →   Source IP
  The recipient address  →   Destination IP
  Postal code / zip      →   Subnet mask
  Post office            →   Router / gateway
  Delivery truck         →   Network packet
  The letter/package     →   Data (HTTP, email, file, etc.)
  Return address         →   Source port
  Recipient door number  →   Destination port
  Country               →   Network (LAN / WAN / Internet)
```

**Key concepts:**

```
IP ADDRESS:
  A unique number identifying a device on a network.
  IPv4: Four numbers, 0-255, separated by dots.
  Example: 192.168.1.50, 10.0.0.1, 8.8.8.8 (Google DNS)

  Two types:
  Private IP: Your machine on local network (192.168.x.x, 10.x.x.x)
  Public IP: Your router's address visible to the internet

LOCALHOST (127.0.0.1):
  "This machine itself."
  When you run a web server locally, you visit 127.0.0.1 or localhost.
  Traffic goes: your app → loopback interface → back to your app.
  Never leaves the computer.

LOOPBACK INTERFACE (lo):
  A virtual network interface Linux always has.
  IP: 127.0.0.1  (IPv4)  or  ::1 (IPv6)
  Used for apps on the same machine to talk to each other.

PORT:
  A numbered "door" on a machine for a specific service.
  Port 80  → HTTP (web)
  Port 443 → HTTPS (secure web)
  Port 22  → SSH (remote terminal)
  Port 3306 → MySQL database
  An IP:Port combination uniquely identifies a service.
  192.168.1.50:80 = "HTTP server on machine 192.168.1.50"
```

---

## 8.2 Networking Commands

---

### Command: `ip addr` (or `ip a`)

**What it does:** Shows all network interfaces and their IP addresses.

**Why it exists:** You need to know your own address to configure servers, check connectivity, or debug network issues.

**Syntax:**
```bash
ip addr
ip a        # Short form
ip addr show eth0   # Show specific interface
```

**Example output:**
```bash
ip a
# 1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536
#     inet 127.0.0.1/8 scope host lo
#
# 2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
#     inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic enp0s3
```

**Reading the output:**
```
lo          → Loopback interface (always 127.0.0.1)
enp0s3      → Ethernet interface (your main network connection)
             (older systems: eth0 or ens33)
inet 10.0.2.15/24   → Your IP address with subnet mask
                       /24 means 255.255.255.0 (class C network)
```

**Legacy command (still works):**
```bash
# Older but still common
ifconfig        # May need: sudo apt install net-tools
```

**Memory Trick:** `ip a` = "What's MY address?" — two letters, fast to type.

---

### Command: `hostname`

**What it does:** Shows or sets the computer's hostname (its name on the network).

**Syntax:**
```bash
hostname            # Show hostname
hostname -I         # Show all IP addresses (capital i)
sudo hostnamectl set-hostname new-name   # Change hostname
```

**Example:**
```bash
hostname
# workshop-linux

hostname -I
# 10.0.2.15 172.17.0.1
```

---

### Command: `ping`

**What it does:** Tests connectivity to another host by sending ICMP packets and measuring response time.

**Why it exists:** The fundamental connectivity test. "Is that machine alive? Can I reach it?"

**Syntax:**
```bash
ping hostname_or_ip
ping -c 4 google.com    # Send exactly 4 packets then stop
ping -i 2 8.8.8.8       # Send every 2 seconds
```

**Examples:**
```bash
# Test internet connectivity
ping -c 4 google.com
# PING google.com (142.250.74.46): 56 data bytes
# 64 bytes from 142.250.74.46: icmp_seq=0 ttl=116 time=15.2 ms
# 64 bytes from 142.250.74.46: icmp_seq=1 ttl=116 time=14.8 ms
# --- google.com ping statistics ---
# 4 packets transmitted, 4 received, 0% packet loss
# round-trip min/avg/max = 14.8/15.0/15.2 ms

# Test localhost
ping -c 2 127.0.0.1

# Test your router (default gateway)
ping -c 2 10.0.2.2
```

**Diagnosing connectivity with ping:**
```
TROUBLESHOOTING WITH PING (in this order):
  1. ping 127.0.0.1         → Is my network stack working?
  2. ping your_router_ip    → Am I connected to the local network?
  3. ping 8.8.8.8           → Can I reach the internet (by IP)?
  4. ping google.com        → Does DNS work? (name → IP resolution)

  If step 3 works but step 4 fails → DNS problem
  If step 2 fails → Local network problem (cable, WiFi, DHCP)
  If step 1 fails → Your machine's network is broken internally
```

**In Linux, ping runs forever by default.** Always use `-c NUMBER` to limit it, or press `Ctrl+C` to stop.

**Memory Trick:** `ping` = sending a "ping" into the dark and listening for the echo.

---

### Command: `curl`

**What it does:** Transfers data from or to a URL. Makes HTTP requests from the terminal.

**Why it exists:** Testing APIs, downloading files, checking if web servers respond — all without a browser. Essential for developers and sysadmins.

**Syntax:**
```bash
curl URL
curl -o filename URL      # Save output to file
curl -I URL               # Show only HTTP headers
curl -L URL               # Follow redirects
```

**Examples:**
```bash
# Fetch a webpage (returns HTML)
curl https://example.com

# Check if a server is responding (headers only)
curl -I https://google.com
# HTTP/2 301
# location: https://www.google.com/
# (Google redirects to www)

# Get your public IP address
curl https://ifconfig.me
# 203.0.113.42

# Download a file
curl -o ubuntu.iso https://releases.ubuntu.com/...

# Test a local API (when running a web server)
curl http://localhost:8080/api/status

# POST data (like submitting a form)
curl -X POST -d "name=Alice&age=30" http://localhost:8080/users
```

**Memory Trick:** `curl` = "Client URL" — it fetches URLs from the command line.

---

### Command: `wget`

**What it does:** Downloads files from the internet. Simpler than curl for pure downloads.

**Syntax:**
```bash
wget URL
wget -O filename URL       # Save as specific filename
wget -q URL                # Quiet mode (no progress output)
wget -c URL                # Continue interrupted download
wget -r URL                # Recursive download (download entire website)
```

**Examples:**
```bash
# Download a file
wget https://example.com/file.tar.gz

# Download and rename
wget -O myfile.tar.gz https://example.com/release-v2.tar.gz

# Resume a broken download
wget -c https://example.com/large_file.iso
```

**curl vs wget:**
```
USE curl WHEN:                    USE wget WHEN:
  Interacting with APIs             Simple file downloads
  Testing HTTP methods              Resuming downloads
  Sending/receiving data            Recursive downloads
  Scripting HTTP workflows          You just need the file
```

---

### Command: `ss` — Socket Statistics

**What it does:** Shows active network connections and listening ports. Modern replacement for `netstat`.

**Syntax:**
```bash
ss -tuln          # Show listening TCP and UDP ports
ss -tunp          # Show with process names
```

**Example:**
```bash
ss -tuln
# Netid  State  Recv-Q  Send-Q  Local Address:Port  Peer Address:Port
# tcp    LISTEN 0       128     0.0.0.0:22           0.0.0.0:*
# tcp    LISTEN 0       128     127.0.0.1:3306       0.0.0.0:*

# Port 22 listening → SSH server is running
# Port 3306 on localhost only → MySQL running, local only
```

---

---

# SECTION 9 — PRACTICAL SYSADMIN MINI LAB

---

## Lab: "System Administration Day One"

**Objective:** Perform a complete sysadmin workflow — users, permissions, packages, monitoring, and networking — using the terminal only.

**Time:** 22 minutes
**Format:** Guided independent practice with checkpoints

---

### LAB SCENARIO

*"You've been brought on as a junior Linux sysadmin for a small development team. Your job today: set up a new team member's environment, configure a shared project directory, install developer tools, check the system's health, and verify network connectivity."*

---

### PART 1: User Setup (5 minutes)

```bash
# Task 1.1: Check who you currently are
whoami
id

# Task 1.2: Create a new user for a team member named "devuser"
sudo adduser devuser
# (Follow the prompts — set a password, skip optional fields)

# Task 1.3: Verify the user was created
id devuser
ls /home/

# Task 1.4: Add devuser to the sudo group (they're a dev, they need it)
sudo usermod -aG sudo devuser

# Task 1.5: Verify group membership
groups devuser
# Expected output: devuser : devuser sudo

# Task 1.6: Switch to devuser and check
su - devuser
whoami
# Output: devuser
id
# Should show: groups=1001(devuser),27(sudo)
exit     # Return to your student account
whoami   # Confirm you're back
```

---

### PART 2: Directory and Permissions Setup (7 minutes)

```bash
# Task 2.1: Create a shared project directory
sudo mkdir /opt/team_project

# Task 2.2: Check current permissions
ls -la /opt/
# Note that /opt/team_project is owned by root

# Task 2.3: Create a "developers" group for shared access
sudo groupadd developers

# Task 2.4: Add both users to the group
sudo usermod -aG developers student
sudo usermod -aG developers devuser

# Task 2.5: Change group ownership of the project directory
sudo chown root:developers /opt/team_project

# Task 2.6: Set permissions so developers group can read and write
sudo chmod 775 /opt/team_project

# Task 2.7: Verify the final permissions
ls -la /opt/
# Expected: drwxrwxr-x 2 root developers 4096 ... team_project

# Task 2.8: Test it — create a file as your student user
touch /opt/team_project/README.md
echo "Team Project - Day 2 Workshop" > /opt/team_project/README.md
cat /opt/team_project/README.md

# Task 2.9: Create a private script (only you can run it)
touch ~/private_script.sh
echo '#!/bin/bash
echo "Private script running for: $(whoami)"' > ~/private_script.sh
chmod 700 ~/private_script.sh
ls -la ~/private_script.sh
# Expected: -rwx------ 1 student student ... private_script.sh
./private_script.sh
# Output: Private script running for: student
```

---

### PART 3: Package Management (4 minutes)

```bash
# Task 3.1: Update package lists
sudo apt update

# Task 3.2: Install developer tools
sudo apt install -y tree net-tools

# Task 3.3: Verify installation
tree /opt/team_project
which tree        # Shows: /usr/bin/tree
which net-tools   # (this is a package, not a single binary)
ifconfig          # Should now work (from net-tools)

# Task 3.4: Search for a package
apt search "system monitor"
# Browse the results — observe descriptions

# Task 3.5: Check what's installed
apt list --installed | grep tree
```

---

### PART 4: Process Monitoring (4 minutes)

```bash
# Task 4.1: See all your running processes
ps aux | grep student

# Task 4.2: Launch two background processes
sleep 300 &
sleep 400 &

# Task 4.3: View your background jobs
jobs -l
# Note the PIDs

# Task 4.4: Open htop (if installed) or top
htop   # Press F4 to filter by your username
# or: top -u student

# Task 4.5: Exit the monitor
# (press q or F10)

# Task 4.6: Kill both sleep processes
pkill sleep
jobs    # Should show "Terminated"

# Task 4.7: Verify they're gone
ps aux | grep sleep
# Should show nothing (or just the grep itself)
```

---

### PART 5: Network Verification (2 minutes)

```bash
# Task 5.1: What is your IP address?
ip a
hostname -I

# Task 5.2: Test internet connectivity
ping -c 3 8.8.8.8
# Expect: 3 received, 0% packet loss

# Task 5.3: Test DNS resolution
ping -c 2 google.com
# If this works but 8.8.8.8 also worked, DNS is working

# Task 5.4: Fetch a URL
curl -I https://example.com
# Should return HTTP/2 200 OK

# Task 5.5: Check what ports are listening
ss -tuln
# Note any open ports
```

---

### Lab Completion Checklist

```
VERIFY ALL TASKS COMPLETE:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Part 1: Users
  ✓ devuser exists: id devuser
  ✓ devuser in sudo group: groups devuser | grep sudo
  ✓ /home/devuser exists: ls /home/

  Part 2: Permissions
  ✓ /opt/team_project exists with 775 and developers group
  ✓ README.md exists in project dir: cat /opt/team_project/README.md
  ✓ private_script.sh is 700: ls -la ~/private_script.sh

  Part 3: Packages
  ✓ tree is installed: which tree
  ✓ tree shows project structure: tree /opt/team_project

  Part 4: Processes
  ✓ Background processes launched and killed successfully
  ✓ ps aux confirms they're gone

  Part 5: Network
  ✓ ping 8.8.8.8 succeeds
  ✓ curl example.com returns HTTP 200
```

---

---

# SECTION 10 — COMMON BEGINNER MISTAKES

---

## Mistake 1: Overusing sudo

**The mistake:** Prefixing every command with `sudo` "just in case."

**Why it's a problem:**
```bash
# These create root-owned files in YOUR home directory:
sudo touch ~/myfile.txt         # Root owns this now
sudo nano ~/config.txt          # Root owns this now
ls -la ~/myfile.txt
# -rw-r--r-- 1 root root 0 ... myfile.txt
# Now YOU can't edit it without sudo!
```

**The rule:** Use `sudo` only when the command actually needs it — installing software, editing `/etc`, managing users. Your home directory and your own files never need sudo.

**Memory check:** If the path starts with `/home/yourname`, you shouldn't need sudo.

---

## Mistake 2: Permission Denied Confusion

**The mistake:** Not understanding WHY permission was denied.

**Systematic diagnosis:**
```bash
# Step 1: What are the file's permissions?
ls -la filename

# Step 2: Who are you?
id

# Step 3: Map it out:
# Are you the owner? → Check owner permissions (rwx------)
# Are you in the group? → Check group permissions (---rwx---)
# Otherwise? → Check other permissions (------rwx)

# Step 4: Fix accordingly
chmod u+w filename      # If you're owner but missing write
sudo chown you filename # If root owns it and you should own it
sudo chmod g+w filename # If group needs write access
```

---

## Mistake 3: `chmod 777` as a Default Fix

**The mistake:** Using `chmod 777` to "fix permission problems" without understanding the cause.

**Why it's dangerous:**
- 777 gives every user on the system read, write, AND execute
- On a web server: world-writable files are a security disaster
- If the machine is shared, any user can modify or delete your files
- SSH will refuse to use keys with 777 permissions

**The right approach:**
1. Diagnose why permission was denied (see Mistake 2)
2. Apply the minimum required permission, not maximum

---

## Mistake 4: Running `apt upgrade` Without `apt update` First

**The mistake:** Upgrading packages without refreshing the package list.

**Result:** You upgrade to whatever was in the local cache last time you updated — possibly weeks old. Or you get "package not found" errors.

**Always pair them:**
```bash
sudo apt update && sudo apt upgrade
```

---

## Mistake 5: Killing the Wrong Process

**The mistake:** Using `pkill firefox` when multiple instances are running, killing ALL of them including one with unsaved work.

**Safe practice:**
```bash
# First find the exact PID
ps aux | grep firefox
# student  1234  ... firefox --tab about:blank   ← main firefox
# student  1235  ... firefox --tab my-work.html  ← the one you want

# Kill specific PID, not all firefox
kill 1234
```

**Another mistake:** Killing a process by name that's a system service:
```bash
pkill ssh   # This kills your OWN SSH session if you're remote!
```

---

## Mistake 6: Misunderstanding the Root User

**The mistake:** Thinking root is "the admin account you log into daily."

**The correct mental model:**
- root is a power tool, not a user identity
- Use your regular account 99% of the time
- Use `sudo command` for specific privileged actions
- Never `sudo -i` (root shell) unless you have a specific, complex reason
- On Ubuntu, the root account has no password by default — by design

**The danger of being "in a root shell":**
```bash
sudo -i         # Now you have a root shell
rm -rf /etc     # EXECUTES IMMEDIATELY — no protection
                # Normal user would need sudo for this — a safety prompt
                # Root shell: no prompt, no mercy
```

---

---

# SECTION 11 — INTERACTIVE QUESTIONS

---

## Conceptual Questions

1. **The Permission Puzzle:**
   *"A file has permissions `-r--r--r--` and is owned by root. You are the owner's user but you're not root. Can you delete this file? Why or why not?"*
   *(Answer: Deleting depends on the DIRECTORY's permissions, not the file's. If you have write access to the directory containing the file, you can delete it — even if you can't edit the file itself. This surprises most students.)*

2. **The Sudo Question:**
   *"If sudo lets you run commands as root, why not just log in as root all the time? What's the actual risk?"*

3. **The Package Manager Question:**
   *"When you run `apt install nginx`, where does the software actually come from? Walk through the full chain."*

4. **The Process Question:**
   *"You close a terminal window. What happens to background processes you started in that terminal? And what about foreground processes?"*
   *(Answer: Foreground processes usually die when the terminal closes. Background processes may also die unless started with `nohup` or similar.)*

5. **The Networking Question:**
   *"Your `ping google.com` fails but `ping 8.8.8.8` succeeds. What specifically is broken and why?"*
   *(Answer: DNS resolution is broken. The network works, but the DNS server isn't resolving names to IPs.)*

---

## Debugging Scenarios

**Scenario 1:**
```bash
$ ./myapp.sh
bash: ./myapp.sh: Permission denied
$ ls -la myapp.sh
-rw-r--r-- 1 student student 512 May 18 myapp.sh
```
*What's wrong and how do you fix it? (No execute permission — chmod +x myapp.sh)*

**Scenario 2:**
```bash
$ cat /etc/shadow
cat: /etc/shadow: Permission denied
$ sudo cat /etc/shadow
[shows hashed passwords]
```
*Why does sudo work here? Why is /etc/shadow protected? What does this file contain?*

**Scenario 3:**
```bash
$ sudo apt install docker
E: Package 'docker' has no installation candidate
```
*What's wrong and what are the steps to fix it?*
*(Answer: 1. Run apt update first. 2. The package might be named differently — try `apt search docker`. 3. May need to add Docker's official repository.)*

---

## Discussion Prompts

1. *"On a server running your company's website, which user should own the web files? Should it be your personal user? Root? A dedicated 'www-data' user? Why?"*

2. *"Why do you think Linux keeps everything in text files for configuration (`/etc/`) instead of a registry like Windows? What are the advantages?"*

3. *"If processes are isolated from each other and need kernel permission to interact, how does your music player know to lower its volume when a YouTube video starts playing? What mechanism makes that communication possible?"*

---

---

# SECTION 12 — DAY 2 RECAP

---

## Complete Knowledge Map

```
DAY 2 MASTERY SUMMARY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

USERS AND GROUPS:
  ✓ Multi-user systems: why isolation matters
  ✓ root: UID 0, the master key holder, never use daily
  ✓ sudo: per-command privilege elevation, logged, safe
  ✓ Principle of Least Privilege: operate with minimum needed
  ✓ /etc/passwd: where user records live
  ✓ Commands: whoami, id, groups, passwd, sudo, useradd, userdel

FILE PERMISSIONS:
  ✓ The 3×3 model: owner/group/others × read/write/execute
  ✓ Reading ls -l output character by character
  ✓ Directories vs files: x on a dir = permission to enter
  ✓ Symbolic notation: chmod u+x, chmod go-w, chmod a+r
  ✓ Numeric notation: 755, 644, 700, 600 and what they mean
  ✓ chown: reassigning file ownership
  ✓ Real patterns: SSH keys (600), public executables (755), scripts (700)

PACKAGE MANAGEMENT:
  ✓ Packages: what they contain (binaries, configs, metadata)
  ✓ Repositories: trusted sources, like a curated App Store
  ✓ Dependencies: why apt installs more than you asked for
  ✓ apt update: refresh catalog (always first)
  ✓ apt install / remove / purge / autoremove
  ✓ apt search / show / list --installed
  ✓ Safe habits: review, purge, autoremove

PROCESSES AND MONITORING:
  ✓ Process lifecycle: created → ready → running → sleeping → dead
  ✓ Foreground vs background: & operator, jobs, fg, bg, Ctrl+Z
  ✓ ps aux: snapshot of all processes
  ✓ top: live dashboard
  ✓ htop: visual, color-coded, mouse-friendly monitor
  ✓ Signals: SIGTERM (polite) vs SIGKILL (force)
  ✓ kill by PID, pkill by name

NETWORKING:
  ✓ IP addresses: unique device identifiers on a network
  ✓ Localhost (127.0.0.1): this machine talking to itself
  ✓ Ports: numbered doors for specific services
  ✓ ip addr: find your IP address
  ✓ ping: test connectivity, diagnose network layers
  ✓ curl: HTTP requests from terminal (APIs, testing)
  ✓ wget: file downloads
  ✓ ss -tuln: see open/listening ports
```

---

## Key Mental Models to Carry Forward

1. **The Office Building** — Users, groups, and permissions are your security architecture
2. **Least Privilege** — Always use minimum access needed. Root is a scalpel, not a hammer
3. **App Store + Dependencies** — Package managers are smarter than manual installs
4. **The Traffic System** — Processes share limited CPU; the OS scheduler manages the flow
5. **The Postal Address** — IPs are addresses; ports are apartment numbers; packets are letters
6. **SIGTERM first, SIGKILL last** — Give processes a chance to clean up before force-killing

---

---

# SECTION 13 — HOMEWORK / PRACTICE TASKS

---

## Homework 1: Permission Mastery Drills

```bash
# Create a practice directory
mkdir ~/permission_drills
cd ~/permission_drills

# Drill 1: Create files with specific permissions
touch private.txt shared.txt executable.sh config.conf

# Set them:
chmod 600 private.txt        # Only you, read/write
chmod 644 shared.txt         # You read/write, others read
chmod 755 executable.sh      # You full, others execute
chmod 440 config.conf        # Owner and group read only

# Verify each one:
ls -la

# Answer these without running commands — check with ls -la after:
# Q1: Can another user edit shared.txt?
# Q2: Can another user run executable.sh?
# Q3: Can root read private.txt? (trick question)
# Q4: What number does drwxr-xr-x translate to?
```

---

## Homework 2: User Management Practice

```bash
# Create a test environment user
sudo adduser testuser

# Create a group
sudo groupadd testgroup

# Add both yourself and testuser to it
sudo usermod -aG testgroup student
sudo usermod -aG testgroup testuser

# Create a shared directory
sudo mkdir /opt/shared_workspace
sudo chown root:testgroup /opt/shared_workspace
sudo chmod 770 /opt/shared_workspace

# Test: Can you create files there?
touch /opt/shared_workspace/test.txt

# Test: Switch to testuser and try
su - testuser
touch /opt/shared_workspace/testuser_file.txt   # Should work
ls /opt/shared_workspace/                         # Should see both files
exit

# Clean up
sudo userdel -r testuser
sudo groupdel testgroup
```

---

## Homework 3: Package Investigation

```bash
# Find and install a package you'll actually use
apt search markdown           # Find markdown-related tools
apt show pandoc               # Read about pandoc
sudo apt install pandoc

# Try it:
echo "# Hello World" > test.md
pandoc test.md -o test.html
cat test.html

# List all packages installed today
apt list --installed 2>/dev/null | grep -v automatic
```

---

## Homework 4: Process Investigation

```bash
# Find the 5 most CPU-intensive processes
ps aux --sort=-%cpu | head -6

# Find the 5 most memory-intensive
ps aux --sort=-%mem | head -6

# Find your own processes only
ps -u $(whoami) -f

# Learn what a specific process is
ps aux | grep [process_name]
# Then google the process name to understand what it does

# Explore /proc filesystem
ls /proc/
cat /proc/uptime          # How long has the system been running?
cat /proc/loadavg         # Current load average
cat /proc/version         # Kernel version
```

---

## Homework 5: Network Exploration

```bash
# Map your network connectivity
ping -c 1 127.0.0.1       # Loopback
ping -c 1 $(ip route | grep default | awk '{print $3}')   # Gateway
ping -c 1 8.8.8.8         # Internet (Google DNS)
ping -c 1 google.com      # DNS resolution

# Download something useful
wget https://raw.githubusercontent.com/torvalds/linux/master/README

# See what's listening on your machine
ss -tuln

# Bonus: Find your gateway address
ip route show
# Look for: default via X.X.X.X dev enp0s3
```

---

---

# SECTION 14 — DAY 3 PREVIEW

---

## Coming on Day 3: "Automate Everything — Scripting, SSH, Git & Developer Workflows"

```
DAY 3 PREVIEW
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

BASH SCRIPTING — Your First Superpower:
  → What a shell script actually is
  → Variables, arguments, input/output
  → Conditionals: if/elif/else
  → Loops: for, while
  → Functions in bash
  → Writing real automation scripts

PRACTICAL SCRIPTING EXAMPLES:
  → Backup script: automatically backup files with datestamps
  → System health check script
  → Bulk file renaming script
  → Directory setup script (like the lab we did manually today)

SSH — Connecting to the World:
  → What SSH is and why it's revolutionary
  → Key-based authentication (no more passwords)
  → SSH config for managing multiple servers
  → SCP: copying files between machines
  → Remote command execution

GIT BASICS IN LINUX:
  → Version control concept
  → git init, clone, add, commit, push, pull
  → Working with GitHub from the terminal
  → .gitignore and Linux workflow

LINUX PRODUCTIVITY TOOLS:
  → grep: search through file content
  → find: locate files by any criteria
  → pipe (|): chain commands into workflows
  → Redirection: >, >>, <, 2>
  → alias: create your own command shortcuts
  → cron: schedule automated tasks
  → tmux: multiple terminals in one window

THE DEVELOPER WORKFLOW:
  → How Linux professionals actually work daily
  → Setting up a development environment
  → Integrating terminal into coding workflow
  → Environment variables and PATH
```

**Day 3 Teaser:**
```bash
# By the end of Day 3, you'll understand this one-liner:
find . -name "*.log" -mtime +7 -exec gzip {} \; 2>/dev/null
# "Find all .log files older than 7 days and compress them"
# All in ONE command. Automated. Repeatable.
```

---

---

# SECTION 15 — INSTRUCTOR NOTES

---

## Pacing Reality Check

```
TIMING GUIDE:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  MODULE                        PLANNED  RISK        CONTINGENCY
  ────────────────────────────  ───────  ──────────  ────────────────────────
  Day 1 Warm-Up                 8 min    Low         Cap at 8 min hard
  Users & Groups                22 min   Medium      Cut userdel demo if tight
  File Permissions              30 min   HIGH        This always runs long.
                                                     If behind: skip 5.7
                                                     scenarios, go to chmod
  Package Management            15 min   Low         apt is fast to demo
  Processes & Monitoring        20 min   Medium      htop is a crowd pleaser,
                                                     don't rush it
  Networking                    13 min   Low         ping is quick, move fast
  Mini Lab                      22 min   Medium      Students need full time.
                                                     Walk room constantly.
  Recap + Preview               10 min   Low         Compress to 5 if needed

  PERMISSIONS IS THE HARDEST MODULE.
  Budget an extra 5 minutes here if possible.
  The numeric notation (octal) confuses most students.
  Draw it on the whiteboard. Do not just show code.
```

---

## Where Students Struggle Most

```
STRUGGLE 1: Reading Permission Strings (HIGH)
  ─────────────────────────────────────────────────────
  Symptom: "I don't know what -rwxr-xr-- means"
  Fix: Stop and decode it character by character on whiteboard
       Ask: "What's the first character? Is it a file or dir?"
            "Next 3 characters — what can the owner do?"
       Make them say it out loud before showing the answer.

STRUGGLE 2: Numeric Permissions (MEDIUM-HIGH)
  ─────────────────────────────────────────────────────
  Symptom: "How is 7 = rwx?"
  Fix: Write the table on the whiteboard:
       r=4, w=2, x=1 → memorize then add
       Have them calculate 755, 644, 700 out loud
  Teaching moment: Binary thinking. 100+010+001 = 111 = 7
  (Don't go deep into binary — just plant the seed)

STRUGGLE 3: sudo vs su vs root (MEDIUM)
  ─────────────────────────────────────────────────────
  Symptom: "When do I use sudo vs su?"
  Fix: Simple rule: "Always sudo. Never su. Never root shell."
       Exception in teaching: su is fine for user switching demos

STRUGGLE 4: Background Jobs (MEDIUM)
  ─────────────────────────────────────────────────────
  Symptom: "Where did my process go when I closed the terminal?"
  Fix: Demonstrate nohup or screen/tmux briefly
       Main message: Don't close the terminal while running things

STRUGGLE 5: apt update vs upgrade (LOW)
  ─────────────────────────────────────────────────────
  Symptom: Running upgrade without update first
  Fix: Always type them together: apt update && apt upgrade
       Explain: update = refresh catalog, upgrade = buy new stuff
```

---

## Engagement Tips

**1. The Permission Decoder Game:**
Write a random `ls -l` line on the whiteboard. First student to decode all 10 characters correctly wins (bragging rights). Do 3 rounds — gets faster each time.

**2. The "What breaks?" experiment:**
Show students a working script. Remove execute permission. Have them run it. See the error. Re-add permission. Run again. Seeing things break and un-break builds intuition faster than explanation.

**3. Live `htop` exploration:**
Open htop. Narrate what you're doing live: "I'm going to open Chrome right now — watch the top processes. See it? There it is. Now let's kill it from htop." Drama and real-time feedback make it memorable.

**4. The sudo safety demonstration:**
```bash
# Create a test file as root
sudo touch /tmp/root_owned.txt
ls -la /tmp/root_owned.txt     # Students see root ownership

# Try to delete as student
rm /tmp/root_owned.txt         # Permission denied
sudo rm /tmp/root_owned.txt    # Works

# Now demonstrate WHY this is good — not annoying
```

**5. The group access revelation:**
After creating the developers group in the lab, switch to devuser and show them accessing `/opt/team_project`. The moment they see cross-user collaboration working via groups is a genuine "aha" moment.

---

## Live Demo Scripts

**Demo 1: The Full Permission Workflow (for permissions section)**
```bash
# Create a file as root — simulate a server deployment scenario
sudo touch /opt/app.conf
sudo nano /opt/app.conf     # Write: APP_ENV=production

# Try to read as student
cat /opt/app.conf            # Permission denied!

# Check why
ls -la /opt/app.conf         # root owned, rw-------

# Fix it — give student read access
sudo chmod o+r /opt/app.conf
cat /opt/app.conf            # Works now

# Give ownership to student
sudo chown student /opt/app.conf
nano /opt/app.conf           # Now editable

# Discuss: is giving everyone read-access to a config file safe?
# When would you NOT do this?
```

**Demo 2: Kill a Frozen Process Dramatically**
```bash
# Start a process that "freezes" (simulate with long sleep)
sleep 9999 &
PID=$!
echo "Process started with PID: $PID"

# Show it in ps
ps aux | grep sleep

# "Kill" it gracefully
kill $PID
sleep 1
ps aux | grep sleep   # Should be gone

# Now force kill a new one
sleep 9999 &
PID=$!
kill -9 $PID
ps aux | grep sleep   # Immediately gone
```

---

---

# SECTION 16 — PDF FORMATTING REFERENCE

---

## Suggested Slide Breakdown

```
SLIDE DECK STRUCTURE (Approx. 48-52 slides)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SECTION              SLIDES    CONTENT
───────────────────  ────────  ──────────────────────────────────────
Title/Agenda         1-2       Day 2 title, what we'll accomplish
Day 1 Recap          3-5       Command review, filesystem map, warm-up
Users & Groups       6-13      Building analogy, root, sudo, /etc/passwd,
                               user commands table
File Permissions     14-26     3×3 matrix, ls -l decoder, symbolic,
                               numeric table, chmod, chown, scenarios
Package Management   27-33     App store analogy, repository concept,
                               apt command reference table
Processes            34-41     Lifecycle diagram, foreground/background,
                               ps/top/htop screenshots, signals table
Networking           42-46     Postal analogy, IP concepts, command demos
Mini Lab             47-49     Lab scenario, checklist, expected outputs
Recap + HW           50-52     Knowledge map, homework list, Day 3 preview
```

---

## Suggested Live Demo Flow

```
LIVE DEMO SEQUENCE (in order of workshop)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

DEMO 1 (Opening):
  → whoami, id, groups
  → "Before we go further — let me show you who I am to this system."

DEMO 2 (Users):
  → sudo adduser demouser → switch with su - demouser → whoami → exit
  → Show the contrast: "As demouser, what can I not do?"

DEMO 3 (Permissions):
  → ls -la on home directory and /etc — decode one line together
  → Create script, fail to run, chmod +x, succeed
  → chmod 600 a file, try to read as another user

DEMO 4 (Package Manager):
  → sudo apt update → sudo apt install htop → htop
  → "That's it. 3 commands. Software installed from a trusted source."

DEMO 5 (Processes):
  → htop live — sort by CPU, find process, F9 to kill a sleep process
  → Launch sleep 500 &, find it, kill it, verify

DEMO 6 (Networking):
  → ip a → ping -c 3 8.8.8.8 → curl -I https://example.com
  → ss -tuln — "See these ports? This is what's open on your machine right now."
```

---

## Suggested Whiteboard Diagrams

```
DIAGRAM 1: LINUX USER MODEL (draw during users section)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌──────────────────────────────────────────┐
  │              LINUX SYSTEM                │
  │                                          │
  │  ┌──────────┐   ┌──────────┐            │
  │  │  student  │   │  alice   │            │
  │  │ uid=1000  │   │ uid=1001 │            │
  │  │ /home/    │   │ /home/   │            │
  │  │ student/  │   │ alice/   │            │
  │  └─────┬─────┘   └──────────┘            │
  │        │ sudo                             │
  │        ▼                                 │
  │  ┌──────────────────────────────────┐   │
  │  │           root (uid=0)           │   │
  │  │    Access to EVERYTHING          │   │
  │  └──────────────────────────────────┘   │
  └──────────────────────────────────────────┘


DIAGRAM 2: PERMISSION MATRIX (draw as a table on whiteboard)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

         │  r  │  w  │  x  │
  ───────┼─────┼─────┼─────┤
  Owner  │  ✓  │  ✓  │  ✗  │  = 6 (4+2+0)
  Group  │  ✓  │  ✗  │  ✗  │  = 4 (4+0+0)
  Others │  ✓  │  ✗  │  ✗  │  = 4 (4+0+0)
  ───────┴─────┴─────┴─────┘
       → chmod 644


DIAGRAM 3: PROCESS LIFECYCLE (draw during processes section)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [Program on disk]
         │
    fork()/exec()
         │
         ▼
  [Created → Ready]──────────────────┐
         │                           │
    gets CPU                    I/O wait
         │                           │
         ▼                           ▼
    [Running] ─── Ctrl+Z ───→ [Stopped/Suspended]
         │                           │
    exits/kills              bg or fg
         │                           │
         ▼                           ▼
    [Dead / Zombie]           [Back to Ready]


DIAGRAM 4: NETWORK LAYERS (draw during networking section)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Your Machine (192.168.1.50)
         │
     (enp0s3 interface)
         │
    Home Router (192.168.1.1) ← your gateway
         │
    ISP Network
         │
    Internet
         │
  Google's Server (142.250.74.46)

  Your data (packets) travel THIS path every time
  you ping google.com


DIAGRAM 5: SUDO FLOW (draw when explaining sudo)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  student types: sudo apt install nginx
        │
        ▼
  [Is student in sudoers/sudo group?]
        │                    │
       YES                   NO
        │                    │
        ▼                    ▼
  [Enter YOUR password]  "student is not in sudoers."
        │                "This incident will be reported."
        ▼
  [Command runs as root]
        │
        ▼
  [Action logged: /var/log/auth.log]
        │
        ▼
  [Back to student prompt]
```

---

## Day 2 Quick Reference Card

*Print this for students:*

```
┌─────────────────────────────────────────────────────────────┐
│              DAY 2 COMMAND QUICK REFERENCE                  │
├───────────────────┬─────────────────────────────────────────┤
│ USERS & GROUPS    │                                         │
│ whoami            │ Show current username                   │
│ id                │ Show UID, GID, all groups               │
│ groups [user]     │ List group memberships                  │
│ passwd            │ Change your password                    │
│ sudo cmd          │ Run cmd as root (stays logged)          │
│ sudo adduser x    │ Create new user x                       │
│ sudo userdel -r x │ Delete user x and home directory        │
│ sudo usermod -aG  │ Add user to a group                     │
│   group user      │                                         │
├───────────────────┼─────────────────────────────────────────┤
│ PERMISSIONS       │                                         │
│ ls -la            │ List with full permission details       │
│ chmod 755 file    │ Set permissions (numeric)               │
│ chmod u+x file    │ Add execute for owner (symbolic)        │
│ chmod go-w file   │ Remove write from group+others          │
│ chown user file   │ Change owner                            │
│ chown user:grp f  │ Change owner and group                  │
│ sudo chown -R u   │ Recursive ownership change              │
│   dir/            │                                         │
├───────────────────┼─────────────────────────────────────────┤
│ PACKAGES (apt)    │                                         │
│ sudo apt update   │ Refresh package list (always first)     │
│ sudo apt upgrade  │ Upgrade installed packages              │
│ sudo apt install  │ Install a package                       │
│ sudo apt remove   │ Uninstall (keep configs)                │
│ sudo apt purge    │ Uninstall + remove configs              │
│ sudo apt autoremov│ Clean unused dependencies               │
│ apt search term   │ Search for packages                     │
│ apt show pkg      │ Show package details                    │
├───────────────────┼─────────────────────────────────────────┤
│ PROCESSES         │                                         │
│ ps aux            │ Snapshot of all processes               │
│ top               │ Live process monitor                    │
│ htop              │ Visual live monitor (install first)     │
│ kill PID          │ Send SIGTERM (graceful stop)            │
│ kill -9 PID       │ Send SIGKILL (force stop)               │
│ pkill name        │ Kill by process name                    │
│ jobs              │ List background jobs in terminal        │
│ command &         │ Run in background                       │
│ fg [n]            │ Bring job n to foreground               │
│ bg [n]            │ Resume suspended job in background      │
├───────────────────┼─────────────────────────────────────────┤
│ NETWORKING        │                                         │
│ ip addr (ip a)    │ Show network interfaces and IPs         │
│ hostname -I       │ Show all IP addresses                   │
│ ping -c 4 host    │ Test connectivity (4 packets)           │
│ curl URL          │ Fetch URL / test HTTP                   │
│ curl -I URL       │ Show HTTP headers only                  │
│ wget URL          │ Download file from URL                  │
│ ss -tuln          │ Show listening ports                    │
├───────────────────┼─────────────────────────────────────────┤
│ PERMISSION NUMBERS│ r=4  w=2  x=1  -=0                     │
│ 777 = rwxrwxrwx   │ DANGEROUS — everyone full access        │
│ 755 = rwxr-xr-x   │ Standard directories/executables        │
│ 644 = rw-r--r--   │ Standard files (docs, configs)          │
│ 700 = rwx------   │ Private executables/dirs                │
│ 600 = rw-------   │ Private files (SSH keys, secrets)       │
└───────────────────┴─────────────────────────────────────────┘
```

---

---

*End of Day 2 Workshop Package*

---

**Workshop Series:** Operating Systems and Practical Linux Mastery
**Day 2 of 3 complete** | Day 3: Scripting, SSH, Git, Automation & Developer Workflows
**Teaching Standard:** MIT OpenCourseWare / Stanford CS / Elite Bootcamp hybrid pedagogy
**Format:** Premium Hands-On Workshop Handbook — PDF Export Ready

---

> *"Permissions aren't bureaucracy. They're architecture. Design them intentionally, and your system works securely. Ignore them, and you've built a house with no locks."*
