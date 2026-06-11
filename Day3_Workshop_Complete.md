# Operating Systems & Practical Linux Mastery
## DAY 3 — COMPLETE WORKSHOP PACKAGE
### "Automate Everything — Scripting, SSH, Git & The Professional Linux Workflow"

---

> **Workshop Series:** Operating Systems and Practical Linux Mastery
> **Day:** 3 of 3
> **Duration:** 2 Hours
> **Level:** Intermediate (Days 1 & 2 Complete)
> **Instructor Package Version:** 1.0

---

---

# SECTION 1 — DAY 3 OVERVIEW

---

## Day Title
**"Automate Everything — Scripting, SSH, Git & The Professional Linux Workflow"**

## Day Tagline
*"The difference between a Linux user and a Linux engineer is one word: automation."*

---

## Learning Objectives

By the end of Day 3, every student will be able to:

1. Explain what shell scripting is and why automation matters in real engineering
2. Write syntactically correct Bash scripts from scratch with confidence
3. Use variables, user input, conditionals, and loops in Bash
4. Build four practical automation scripts that solve real problems
5. Understand what SSH is and how remote server access works
6. Use `ssh` and `scp` for remote connections and file transfers
7. Understand what version control is and why Git exists
8. Run a complete Git workflow: init → add → commit → log
9. Describe the Linux professional landscape across DevOps, cloud, security, and AI/ML
10. Have a clear, actionable roadmap for continuing their Linux journey independently

---

## Expected Outcomes

| What Students Walk In With | What Students Walk Out With |
|---|---|
| Terminal navigation & file skills | Ability to script and automate terminal tasks |
| Permission and user knowledge | Scripts that enforce and leverage permissions |
| Package management ability | Scripts that automate software setup |
| Manual repetitive workflows | Automated, repeatable solutions |
| No scripting experience | 4 working Bash scripts they wrote themselves |
| No Git experience | Understanding of version control + first commit |
| "Linux is a tool" mindset | "Linux is a platform" engineering mindset |

---

## Required Setup

```
PRE-DAY 3 CHECKLIST:
  ✓ Ubuntu VM from Days 1-2 is running
  ✓ Terminal open and warmed up
  ✓ All Day 2 packages installed (htop, tree, curl, wget)
  ✓ /home/student/projects/ directory exists from Day 1 lab
  ✓ Git not yet installed (we install it live as first demo)
  ✓ Text editor available: nano (already installed)

VERIFY BEFORE CLASS:
  student@linux:~$ bash --version
  GNU bash, version 5.x.x
  student@linux:~$ echo $SHELL
  /bin/bash
  student@linux:~$ which bash
  /bin/bash
```

---

## Teaching Philosophy for Day 3

Day 3 is the **synthesis and launch** session. Everything from Day 1 and Day 2 gets pulled together into a coherent engineering identity.

**1. From Commands to Programs**
Students have been running individual commands. Day 3 teaches them to chain commands into programs — scripts. This is a fundamental cognitive leap: from *using* tools to *building* tools.

**2. The Automation Mindset**
Every engineer eventually hits a point where they ask: *"I just did this manually for the 12th time — is there a better way?"* Day 3 answers that question permanently. Automation isn't laziness. It's engineering.

**3. Git as a Superpower, Not a Tool**
Git is not just about saving files. It's about having a time machine, a collaboration protocol, and a professional portfolio. Frame it that way — not as yet another command to memorize.

**4. Launch, Not Conclusion**
Day 3 should not feel like an ending. It should feel like a beginning. Students leave knowing what they know, knowing what they don't yet know, and having a concrete roadmap to get there. The goal is *momentum*, not just completion.

---

---

# SECTION 2 — COMPLETE 2-HOUR TIMELINE

---

```
TOTAL TIME: 120 minutes
THEME: Build → Automate → Connect → Deploy → Continue
```

---

### 00:00 – 00:08 | OPENING: The Engineering Mindset Shift

**Topic:** Why automation changes everything
**Duration:** 8 minutes
**Teaching Approach:** Story + real-world example

**What to Do:**
- Tell this story: *"A sysadmin at a company had to set up a new developer environment every time someone joined. It took 4 hours. They wrote a Bash script. Now it takes 4 minutes. They reclaim weeks of their life every year."*
- Show the Day 3 teaser from Day 2: `find . -name "*.log" -mtime +7 -exec gzip {} \;`
- Say: *"By the time we finish today, you'll read that like English."*
- Drop the challenge: *"You will write your own backup script today. From scratch. And it will work."*

---

### 00:08 – 00:18 | MODULE 0: Day 2 Recap + Warm-Up

**Topic:** Permission + process + networking refresher
**Duration:** 10 minutes
**Teaching Approach:** Live terminal exercises

---

### 00:18 – 00:38 | MODULE 1: Introduction to Shell Scripting

**Topic:** What scripting is, why it exists, bash fundamentals
**Duration:** 20 minutes
**Teaching Approach:** Analogy → demo → first script

**Sub-sections:**
- 00:18–00:23 → What a script is, shebang, chmod +x
- 00:23–00:30 → Variables, echo, read
- 00:30–00:38 → Comments, command substitution, first real script

**Demo:** Write and run "Hello World" → upgrade to an interactive greeting script.
**Expected Understanding:** Students understand what makes a script work.

---

### 00:38 – 01:00 | MODULE 2: Control Flow in Bash

**Topic:** if/else, for loops, while loops, conditions
**Duration:** 22 minutes
**Teaching Approach:** Decision tree analogy → live demo → exercises

**Sub-sections:**
- 00:38–00:46 → if/elif/else with real examples
- 00:46–00:55 → for loops with real automation examples
- 00:55–01:00 → while loops, combining concepts

**Demo:** Build a file checker script and a bulk directory creator.

---

### 01:00 – 01:20 | MODULE 3: Practical Automation Projects

**Topic:** 4 complete automation scripts
**Duration:** 20 minutes
**Teaching Approach:** Guided live build — students code alongside instructor

**Projects:**
- System Info Script
- Backup Script
- File Organizer
- Project Setup Script

---

### 01:20 – 01:30 | MODULE 4: SSH and Remote Systems

**Topic:** SSH, scp, remote access concept
**Duration:** 10 minutes
**Teaching Approach:** Story + command demos

---

### 01:30 – 01:45 | MODULE 5: Git from the Terminal

**Topic:** Version control, git init/add/commit/log
**Duration:** 15 minutes
**Teaching Approach:** Time machine analogy → live workflow

---

### 01:45 – 02:00 | MODULE 6: Final Lab + Closing

**Topic:** Integrated capstone lab + roadmap + graduation
**Duration:** 15 minutes
**Teaching Approach:** Independent challenge + ceremony

---

---

# SECTION 3 — QUICK RECAP OF DAY 2

---

## 3.1 Conceptual Warm-Up — Cold Call Round

```
DAY 2 RAPID FIRE CHECK:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Q: What does chmod 755 mean in plain English?
  A: Owner: full access. Group and others: read + execute.

  Q: What is the difference between kill and kill -9?
  A: kill sends SIGTERM (polite request). kill -9 sends SIGKILL (immediate).

  Q: If a file is -rw------- and you own it, what can you do?
  A: Read and write. Cannot execute. Others cannot do anything.

  Q: What does apt update actually do?
  A: Refreshes the local package database — does NOT install anything.

  Q: What does ping 8.8.8.8 test that ping google.com doesn't?
  A: Network connectivity WITHOUT DNS. Tests if the internet is reachable
     by raw IP, bypassing name resolution.

  Q: What does sudo stand for? What does it do?
  A: Super User DO. Runs one command with root privileges, logs the action.
```

---

## 3.2 Terminal Warm-Up Exercises

```bash
# Warm-up 1: Permission chain
mkdir ~/day3_scripts
cd ~/day3_scripts
touch warmup.sh
chmod 755 warmup.sh
ls -la warmup.sh
# Confirm: -rwxr-xr-x

# Warm-up 2: Process snapshot
ps aux | grep bash   # How many bash processes are running?

# Warm-up 3: Network check
ping -c 2 8.8.8.8

# Warm-up 4: Check your shell
echo "My shell is: $SHELL"
echo "My username is: $USER"
echo "My home is: $HOME"
```

**Instructor note:** These three variables (`$SHELL`, `$USER`, `$HOME`) are a preview of what's coming in Module 1. When students see them work in the warm-up, they'll recognize them again in scripts — building continuity.

---

---

# SECTION 4 — INTRODUCTION TO SHELL SCRIPTING

---

## 4.1 Why Scripting Exists — The Engineer's Problem

### The Story

Picture an engineer who manages a development server. Every Monday morning, they have to:

1. Check disk space on 5 directories
2. Delete log files older than 7 days
3. Back up the database
4. Restart three services
5. Email a report to the team

Doing this manually takes 45 minutes. Every. Single. Monday.

One afternoon they spend 2 hours writing a shell script. Now it takes 3 seconds. And they never do it manually again.

**That is shell scripting.** Turning repetitive, error-prone manual work into automated, reliable, repeatable programs.

```
THE AUTOMATION ROI
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Task:        Create a project folder structure
  Manual:      mkdir src, mkdir tests, mkdir docs, mkdir scripts... (8 commands)
  Script:      ./setup_project.sh myapp  (1 command, always consistent)

  Task:        Set up a new developer's machine
  Manual:      4 hours of installations, configs, environment setup
  Script:      ./onboarding.sh  (15 minutes, zero errors)

  Task:        Backup important files
  Manual:      Remember to do it... copy files... name them... (often forgotten)
  Script:      Runs automatically at 2am every day via cron (never forgotten)

  REAL-WORLD SCALE:
  Netflix, Google, Amazon → server fleets of millions of machines.
  No human configures each one manually.
  They write scripts. Scripts run scripts. Automation all the way down.
```

---

## 4.2 What Is a Shell Script?

### The Recipe Analogy

A recipe is a list of instructions written once, followed the same way every time.

A shell script is a list of terminal commands written in a text file, executed by the shell in sequence — the same way every time.

```
SHELL SCRIPT = A RECIPE FOR YOUR TERMINAL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  RECIPE                           SHELL SCRIPT
  ──────────────────────────────   ──────────────────────────────
  Written on paper                 Written in a .sh text file
  Followed by a chef               Executed by the shell (bash)
  Step 1, then step 2...           Command 1, then command 2...
  Ingredients vary per batch       Variables change per run
  Can have "if roasting → 200°C"   Can have if/else logic
  Can say "repeat 5 times"         Can have loops
  Result: a dish                   Result: completed automated task
```

**What is Bash?**
```
BASH = Bourne Again SHell

The shell is the program that reads your commands and executes them.
Bash is the most common shell on Linux systems.
When you write a .sh file that starts with #!/bin/bash,
you're telling the OS: "Use the Bash program to interpret these commands."

Shell scripting languages (bash, zsh, sh, fish) are REAL programming languages.
They have variables, conditionals, loops, functions, error handling.
They're just specialized for operating system automation.
```

---

## 4.3 The Linux Automation Philosophy

```
"If you're doing something more than twice, automate it."
— Sysadmin wisdom

"Automation is not lazy engineering. It's elegant engineering."
— DevOps culture

THE UNIX PHILOSOPHY APPLIED TO SCRIPTING:
  ✓ Small scripts that do one thing well
  ✓ Pipe scripts together for complex workflows
  ✓ Prefer text output (can be processed by other scripts)
  ✓ Make scripts reusable with parameters/arguments
  ✓ Test scripts thoroughly before automating critical systems
```

---

---

# SECTION 5 — BASH SCRIPTING FUNDAMENTALS

---

## 5.1 Your First Script — The Structure

Every Bash script follows this skeleton:

```bash
#!/bin/bash
# This is a comment — the shell ignores it
# Author: Your Name
# Purpose: What this script does

# Your commands go here
echo "Hello, World!"
```

### The Shebang Line: `#!/bin/bash`

```
THE SHEBANG EXPLAINED:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  #!         = "Shebang" (sharp + bang)
               This special sequence must be the VERY FIRST LINE
               It tells the OS: "what program should interpret this file?"

  /bin/bash  = The path to the Bash interpreter

  Result:
  When you run ./script.sh, the OS reads line 1,
  finds /bin/bash, hands the file to Bash for execution.

  Without the shebang:
  The OS guesses. Sometimes works. Often doesn't. Never rely on it.

  OTHER SHEBANGS YOU'LL SEE:
  #!/usr/bin/python3    → Python script
  #!/usr/bin/env bash   → Portable bash (finds bash anywhere on the system)
  #!/bin/sh             → POSIX sh (most compatible, fewest features)
```

### Making a Script Executable

```bash
# Create the script
nano hello.sh

# Add content:
#!/bin/bash
echo "Hello from my first script!"
echo "Current time: $(date)"
echo "Running as: $USER"

# Save: Ctrl+O → Enter → Ctrl+X

# Make it executable
chmod +x hello.sh

# Run it
./hello.sh
```

**Why `./`?**
```
THE ./ REQUIREMENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  When you type a command, bash searches directories in $PATH.
  $PATH doesn't include your current directory (for security).

  ./hello.sh means: "Run hello.sh in the CURRENT directory"
  hello.sh alone → bash looks in $PATH → not found → error

  You can also run with: bash hello.sh
  (This bypasses the need for execute permission)

  SECURITY REASON:
  Imagine typing 'ls' and a malicious 'ls' script in your
  current directory ran instead of /bin/ls.
  ./ requirement prevents this attack vector.
```

---

## 5.2 Variables

**What they are:** Named containers that store values for reuse.

**Why they exist:** Without variables, you'd repeat the same values everywhere. Change it in one place, it changes everywhere — that's the power.

```bash
# DECLARING VARIABLES (no spaces around =)
name="Alice"
age=30
project_dir="/home/student/projects"

# WRONG:
name = "Alice"    # FAILS — spaces around = break bash syntax
                  # Bash reads 'name' as a command with = and "Alice" as args

# USING VARIABLES (prefix with $)
echo "Hello, $name"
echo "You are $age years old"
echo "Project lives at: $project_dir"

# CURLY BRACES (use when variable name is adjacent to text)
filename="report"
echo "File: ${filename}_2026.txt"    # report_2026.txt
echo "File: $filename_2026.txt"      # WRONG — looks for var named $filename_2026
```

**Special Built-in Variables:**
```bash
# These always exist in bash — no need to declare
echo $USER        # Current username
echo $HOME        # Home directory path
echo $PWD         # Current working directory (same as pwd command)
echo $SHELL       # Path to current shell
echo $HOSTNAME    # Computer's hostname
echo $$           # PID of current bash process
echo $0           # Name of the current script
echo $1           # First argument passed to script
echo $2           # Second argument
echo $#           # Total number of arguments
echo $?           # Exit code of last command (0=success, non-zero=error)
echo $@           # All arguments as separate items
```

**Script Arguments — Making Scripts Flexible:**
```bash
#!/bin/bash
# Script: greet.sh
# Usage: ./greet.sh Alice Developer

name=$1
role=$2

echo "Welcome, $name!"
echo "Your role is: $role"
echo "This script was: $0"
echo "Total args given: $#"
```

```bash
./greet.sh Alice Developer
# Welcome, Alice!
# Your role is: Developer
# This script was: ./greet.sh
# Total args given: 2
```

**Common Mistake:** Spaces in variable assignment:
```bash
name = "Alice"   # WRONG: bash tries to run command named 'name'
name="Alice"     # RIGHT: direct assignment, no spaces
```

---

## 5.3 Input and Output

### `echo` — Printing Output

```bash
echo "Simple message"
echo "Hello, $USER"            # Variable expansion
echo -e "Line1\nLine2\nLine3"  # -e enables escape sequences
echo -n "No newline at end"    # -n suppresses trailing newline

# Colors in echo (impress your audience)
echo -e "\e[32mThis is GREEN text\e[0m"
echo -e "\e[31mThis is RED text\e[0m"
echo -e "\e[34mThis is BLUE text\e[0m"
```

### `read` — Taking User Input

```bash
#!/bin/bash
echo "What is your name?"
read user_name

echo "What is your favorite language?"
read language

echo "Hello, $user_name! Nice choice with $language."
```

**read options:**
```bash
read -p "Enter your name: " name    # Prompt on same line
read -s password                    # Silent (no echo — for passwords)
read -t 10 answer                   # Timeout after 10 seconds
read -r line                        # Raw mode (backslashes not special)
```

**Interactive script example:**
```bash
#!/bin/bash
read -p "Enter your username: " username
read -sp "Enter your password: " password
echo ""   # New line after hidden password input
echo "Welcome, $username. Password received (not shown)."
```

---

## 5.4 Comments

```bash
#!/bin/bash
# Single line comment — bash ignores this entire line

echo "Hello"   # Inline comment — everything after # is ignored

# Multi-line "comment" using :
: '
This is a block of text
that bash will not execute.
Useful for longer documentation.
'

echo "Script continues here"
```

**When to write comments:**
```
COMMENT RULE FOR SCRIPTS:
  ✓ Comment WHY, not WHAT
  ✓ Comment non-obvious decisions
  ✓ Comment workarounds for known quirks
  ✗ Don't comment things that are self-explanatory
  ✗ "# increment counter" above counter++ is unnecessary

GOOD:  # Use -r flag because filenames may contain spaces
BAD:   # echo the username
       echo $USER
```

---

## 5.5 Command Substitution

**What it is:** Capturing the output of a command and using it as a value.

**Analogy:** Like asking a colleague a question mid-sentence: *"Send this to [whoever is on duty today]."* The "whoever is on duty today" gets evaluated and replaced with the actual name.

```bash
# TWO EQUIVALENT SYNTAXES:
today=$(date)           # Modern syntax (preferred)
today=`date`            # Legacy backtick syntax (still works, less readable)

echo "Today is: $today"

# Inline usage:
echo "Current directory: $(pwd)"
echo "Files here: $(ls | wc -l)"
echo "Free memory: $(free -h | grep Mem | awk '{print $4}')"
echo "Uptime: $(uptime -p)"
```

**Practical command substitution:**
```bash
#!/bin/bash
# Create a backup with today's date in the filename
backup_date=$(date +%Y-%m-%d)
backup_name="backup_${backup_date}.tar.gz"

echo "Creating backup: $backup_name"
# tar -czf ~/backups/$backup_name ~/important_files/
```

---

## 5.6 Exit Codes — The Handshake Between Commands

```bash
# Every command exits with a code
# 0 = success
# Non-zero = failure (the specific number means something)

ls /tmp
echo "Exit code: $?"    # 0 — success

ls /nonexistent
echo "Exit code: $?"    # 2 — "No such file or directory"

# Using exit codes in scripts
#!/bin/bash
ping -c 1 google.com > /dev/null 2>&1
if [ $? -eq 0 ]; then
    echo "Internet: connected"
else
    echo "Internet: offline"
fi

# Exit your own script with a code
exit 0    # Signal success to whatever ran your script
exit 1    # Signal failure
```

---

---

# SECTION 6 — CONTROL FLOW IN BASH

---

## 6.1 If Statements — Making Decisions

### The Analogy

An if statement is a fork in the road. Before taking a road, you check a condition. If it's true, go left. Otherwise, go right.

```
DECISION FLOW:
  ┌─────────────────┐
  │  Check condition │
  └────────┬────────┘
           │
     ┌─────┴─────┐
     │           │
   TRUE        FALSE
     │           │
     ▼           ▼
  [Do A]      [Do B]
```

### Basic If Syntax

```bash
#!/bin/bash
# IF statement structure:
if [ condition ]; then
    # commands if condition is TRUE
elif [ other_condition ]; then
    # commands if first was false but this is TRUE
else
    # commands if ALL conditions are FALSE
fi    # "fi" = "if" backwards — ends the block
```

**CRITICAL SPACING RULE:**
```bash
if [ condition ]      # CORRECT: spaces inside brackets
if [condition]        # WRONG: no spaces inside brackets
if [ condition];      # WRONG: space before ] but not after
```

### Comparison Operators

```
STRING COMPARISONS:
  [ "$a" = "$b" ]      → strings are equal
  [ "$a" != "$b" ]     → strings are NOT equal
  [ -z "$a" ]          → string is empty (zero length)
  [ -n "$a" ]          → string is NOT empty

INTEGER COMPARISONS:
  [ $a -eq $b ]        → equal
  [ $a -ne $b ]        → not equal
  [ $a -lt $b ]        → less than
  [ $a -le $b ]        → less than or equal
  [ $a -gt $b ]        → greater than
  [ $a -ge $b ]        → greater than or equal

FILE/DIRECTORY TESTS:
  [ -f filename ]      → file exists and is a regular file
  [ -d dirname ]       → directory exists
  [ -e path ]          → path exists (file or directory)
  [ -r filename ]      → file is readable
  [ -w filename ]      → file is writable
  [ -x filename ]      → file is executable
  [ -s filename ]      → file exists and is NOT empty

LOGICAL OPERATORS:
  [ cond1 ] && [ cond2 ]   → AND: both must be true
  [ cond1 ] || [ cond2 ]   → OR: at least one must be true
  [ ! condition ]           → NOT: reverses the condition
```

### Practical If Examples

```bash
#!/bin/bash
# Example 1: Check if a file exists
filename="data.txt"
if [ -f "$filename" ]; then
    echo "File found: $filename"
    cat "$filename"
else
    echo "File not found. Creating it..."
    touch "$filename"
    echo "Created: $filename"
fi
```

```bash
#!/bin/bash
# Example 2: Check if user is root
if [ $USER = "root" ]; then
    echo "Running as root — be careful!"
elif [ $(id -u) -eq 0 ]; then
    echo "Running with root UID"
else
    echo "Running as regular user: $USER"
fi
```

```bash
#!/bin/bash
# Example 3: Validate arguments
if [ $# -eq 0 ]; then
    echo "Error: No arguments provided."
    echo "Usage: $0 <filename>"
    exit 1
fi
echo "Processing: $1"
```

---

## 6.2 For Loops — Repeating Actions

### The Analogy

A for loop is a assembly line worker. The worker performs the same action on every item that comes down the line — one at a time, systematically.

### Basic For Loop Syntax

```bash
for variable in list; do
    # commands using $variable
done
```

### Practical For Loop Examples

```bash
#!/bin/bash
# Example 1: Loop over a list of words
for color in red green blue yellow; do
    echo "Color: $color"
done
# Output:
# Color: red
# Color: green
# Color: blue
# Color: yellow
```

```bash
#!/bin/bash
# Example 2: Loop over a numeric range
for i in {1..5}; do
    echo "Count: $i"
done

# C-style numeric loop
for ((i=1; i<=5; i++)); do
    echo "Number: $i"
done
```

```bash
#!/bin/bash
# Example 3: Loop over files (real-world use)
for file in /var/log/*.log; do
    size=$(du -sh "$file" | cut -f1)
    echo "$file → Size: $size"
done
```

```bash
#!/bin/bash
# Example 4: Create bulk directories (the Day 2 teaser, solved!)
project_name=$1
for dir in src tests docs scripts configs; do
    mkdir -p "${project_name}/${dir}"
    echo "Created: ${project_name}/${dir}"
done
echo "Project $project_name structure ready!"
```

```bash
# Running it:
./setup.sh mywebapp
# Created: mywebapp/src
# Created: mywebapp/tests
# Created: mywebapp/docs
# Created: mywebapp/scripts
# Created: mywebapp/configs
# Project mywebapp structure ready!
```

---

## 6.3 While Loops — Repeating Until a Condition Changes

**When to use:** When you don't know how many iterations you need upfront — you repeat while something is true.

```bash
#!/bin/bash
# Example 1: Basic countdown
count=5
while [ $count -gt 0 ]; do
    echo "Countdown: $count"
    count=$((count - 1))   # Arithmetic: $((expression))
done
echo "Launch!"
```

```bash
#!/bin/bash
# Example 2: Wait for a file to appear (real automation pattern)
echo "Waiting for data.txt to appear..."
while [ ! -f "data.txt" ]; do
    echo "Not found yet, checking again in 2s..."
    sleep 2
done
echo "data.txt found! Processing..."
cat data.txt
```

```bash
#!/bin/bash
# Example 3: Read a file line by line
while IFS= read -r line; do
    echo "Processing: $line"
done < input.txt
```

---

## 6.4 Bash Arithmetic

```bash
# Arithmetic in bash uses $(( ))
a=10
b=3

echo $((a + b))    # 13
echo $((a - b))    # 7
echo $((a * b))    # 30
echo $((a / b))    # 3 (integer division only!)
echo $((a % b))    # 1 (modulo — remainder)
echo $((a ** 2))   # 100 (exponentiation)

# Increment / decrement
count=0
count=$((count + 1))
((count++))          # Also works
((count += 5))       # Add 5
```

---

## 6.5 Functions in Bash

**What they are:** Named blocks of reusable code. Write once, call many times.

```bash
#!/bin/bash
# Define a function
greet_user() {
    local name=$1   # 'local' limits variable to this function only
    echo "Hello, $name! Welcome to Linux."
}

log_message() {
    local level=$1
    local message=$2
    local timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    echo "[$timestamp] [$level] $message"
}

# Call the functions
greet_user "Alice"
greet_user "Bob"
log_message "INFO" "Script started"
log_message "ERROR" "File not found"
```

```
OUTPUT:
Hello, Alice! Welcome to Linux.
Hello, Bob! Welcome to Linux.
[2026-05-18 10:30:00] [INFO] Script started
[2026-05-18 10:30:00] [ERROR] File not found
```

---

---

# SECTION 7 — PRACTICAL AUTOMATION MINI PROJECTS

---

## Project 1: System Information Script

**Goal:** Generate a clean system health report with one command.

**Why it matters:** Sysadmins check these stats constantly. Having a single script that displays everything is infinitely more efficient than running commands one-by-one.

```bash
#!/bin/bash
# ============================================
# Script: sysinfo.sh
# Purpose: Display key system information
# Usage: ./sysinfo.sh
# ============================================

# --- Color codes for pretty output ---
RED='\e[31m'
GREEN='\e[32m'
YELLOW='\e[33m'
BLUE='\e[34m'
BOLD='\e[1m'
RESET='\e[0m'

# --- Helper function ---
print_header() {
    echo -e "\n${BOLD}${BLUE}=== $1 ===${RESET}"
}

print_info() {
    echo -e "  ${GREEN}▸${RESET} $1: ${YELLOW}$2${RESET}"
}

# --- Script start ---
clear
echo -e "${BOLD}╔══════════════════════════════════════╗${RESET}"
echo -e "${BOLD}║      SYSTEM INFORMATION REPORT       ║${RESET}"
echo -e "${BOLD}╚══════════════════════════════════════╝${RESET}"
echo -e "  Generated: $(date '+%A, %B %d %Y at %H:%M:%S')"

# --- System ---
print_header "SYSTEM"
print_info "Hostname" "$(hostname)"
print_info "OS" "$(cat /etc/os-release | grep PRETTY_NAME | cut -d= -f2 | tr -d '\"')"
print_info "Kernel" "$(uname -r)"
print_info "Architecture" "$(uname -m)"
print_info "Uptime" "$(uptime -p)"

# --- User ---
print_header "USER"
print_info "Current User" "$USER"
print_info "Home Directory" "$HOME"
print_info "Shell" "$SHELL"
print_info "Groups" "$(groups)"

# --- CPU ---
print_header "CPU"
print_info "Model" "$(grep 'model name' /proc/cpuinfo | head -1 | cut -d: -f2 | xargs)"
print_info "Cores" "$(nproc)"
print_info "Load Average" "$(uptime | awk -F'load average:' '{print $2}')"

# --- Memory ---
print_header "MEMORY"
total_mem=$(free -h | grep Mem | awk '{print $2}')
used_mem=$(free -h | grep Mem | awk '{print $3}')
free_mem=$(free -h | grep Mem | awk '{print $4}')
print_info "Total RAM" "$total_mem"
print_info "Used RAM" "$used_mem"
print_info "Free RAM" "$free_mem"

# --- Disk ---
print_header "DISK"
print_info "Root Partition Usage" "$(df -h / | awk 'NR==2 {print $3 " used of " $2 " (" $5 " full)"}')"
print_info "Home Usage" "$(du -sh $HOME 2>/dev/null | awk '{print $1}')"

# --- Network ---
print_header "NETWORK"
print_info "Hostname" "$(hostname)"
print_info "Local IP" "$(hostname -I | awk '{print $1}')"

echo -e "\n${BOLD}${GREEN}Report complete.${RESET}\n"
```

**Make it executable and run:**
```bash
chmod +x sysinfo.sh
./sysinfo.sh
```

**Code Walkthrough:**
```
LINE BY LINE EXPLANATION:
  RED='\e[31m'        → ANSI escape code for red terminal color
  print_header()      → Reusable function (write once, call many times)
  cat /etc/.../       → Read OS info file
  cut -d= -f2         → Split on '=' delimiter, take field 2
  tr -d '\"'          → Delete quote characters from output
  grep 'model name'   → Find CPU info in /proc/cpuinfo
  awk '{print $3}'    → Print third space-separated column
  NR==2               → Second row of output (skip header)
  2>/dev/null         → Send errors to null (suppress them)
```

---

## Project 2: Automated Backup Script

**Goal:** Backup a directory with a timestamped archive, keep last 5 backups, report status.

**Why it matters:** Data loss is catastrophic. Automated backups are standard professional practice. Every server, every team, every project needs them.

```bash
#!/bin/bash
# ============================================
# Script: backup.sh
# Purpose: Back up a directory with timestamp
# Usage: ./backup.sh <source_directory> [backup_destination]
# ============================================

# --- Configuration ---
SOURCE_DIR=${1:-"$HOME/projects"}             # Default: ~/projects
BACKUP_DIR=${2:-"$HOME/backups"}              # Default: ~/backups
MAX_BACKUPS=5                                  # Keep last 5 backups
TIMESTAMP=$(date '+%Y-%m-%d_%H-%M-%S')
BACKUP_NAME="backup_${TIMESTAMP}.tar.gz"
BACKUP_PATH="${BACKUP_DIR}/${BACKUP_NAME}"

# --- Validation ---
if [ ! -d "$SOURCE_DIR" ]; then
    echo "ERROR: Source directory '$SOURCE_DIR' does not exist."
    echo "Usage: $0 <source_directory> [backup_destination]"
    exit 1
fi

# --- Create backup directory if needed ---
if [ ! -d "$BACKUP_DIR" ]; then
    echo "Creating backup directory: $BACKUP_DIR"
    mkdir -p "$BACKUP_DIR"
fi

# --- Perform backup ---
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "  BACKUP STARTED"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "  Source:  $SOURCE_DIR"
echo "  Dest:    $BACKUP_PATH"
echo "  Time:    $(date)"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

# Create compressed archive
tar -czf "$BACKUP_PATH" -C "$(dirname $SOURCE_DIR)" "$(basename $SOURCE_DIR)" 2>/dev/null

# --- Check if backup succeeded ---
if [ $? -eq 0 ]; then
    SIZE=$(du -sh "$BACKUP_PATH" | awk '{print $1}')
    echo "  ✓ Backup successful!"
    echo "  ✓ Archive: $BACKUP_NAME ($SIZE)"
else
    echo "  ✗ Backup FAILED!"
    exit 1
fi

# --- Rotate old backups (keep only MAX_BACKUPS most recent) ---
BACKUP_COUNT=$(ls -1 "$BACKUP_DIR"/backup_*.tar.gz 2>/dev/null | wc -l)

if [ "$BACKUP_COUNT" -gt "$MAX_BACKUPS" ]; then
    echo ""
    echo "  Rotating old backups (keeping last $MAX_BACKUPS)..."
    ls -1t "$BACKUP_DIR"/backup_*.tar.gz | tail -n +$((MAX_BACKUPS + 1)) | while read old_backup; do
        rm "$old_backup"
        echo "  Removed: $(basename $old_backup)"
    done
fi

# --- Final report ---
echo ""
echo "  Current backups ($(ls -1 "$BACKUP_DIR"/backup_*.tar.gz 2>/dev/null | wc -l) total):"
ls -1t "$BACKUP_DIR"/backup_*.tar.gz 2>/dev/null | while read f; do
    echo "    $(basename $f)"
done

echo ""
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "  BACKUP COMPLETE"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
```

**Usage:**
```bash
chmod +x backup.sh

# Backup your projects folder
./backup.sh ~/projects ~/backups

# Run multiple times to see rotation working
./backup.sh ~/projects
./backup.sh ~/projects
./backup.sh ~/projects
```

**Code Walkthrough:**
```
${1:-"$HOME/projects"}   → Use $1 if provided, otherwise default to ~/projects
tar -czf                 → Create (c) Compressed (z) archive as File (f)
-C dirname               → Change to this directory before archiving
$? -eq 0                 → Check exit code of last command
ls -1t | tail -n +6      → List time-sorted, skip first 5, delete the rest
du -sh                   → Disk Usage, Summary, Human-readable
```

---

## Project 3: File Organizer Script

**Goal:** Automatically sort files in a directory into subdirectories by file type.

**Why it matters:** Downloads folders become chaos. This script is a practical, daily-use automation that demonstrates real productivity power.

```bash
#!/bin/bash
# ============================================
# Script: organize.sh
# Purpose: Sort files in a directory by type
# Usage: ./organize.sh [target_directory]
# ============================================

TARGET=${1:-"$HOME/Downloads"}
MOVED=0
SKIPPED=0

echo "Organizing: $TARGET"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

# Create category directories
mkdir -p "$TARGET/Images"
mkdir -p "$TARGET/Documents"
mkdir -p "$TARGET/Videos"
mkdir -p "$TARGET/Audio"
mkdir -p "$TARGET/Archives"
mkdir -p "$TARGET/Scripts"
mkdir -p "$TARGET/Other"

# --- Organize each file ---
for file in "$TARGET"/*; do
    # Skip if it's a directory
    if [ -d "$file" ]; then
        continue
    fi

    # Get file extension (lowercase)
    filename=$(basename "$file")
    extension="${filename##*.}"
    extension=$(echo "$extension" | tr '[:upper:]' '[:lower:]')
    dest=""

    case "$extension" in
        jpg|jpeg|png|gif|bmp|svg|webp|ico)
            dest="$TARGET/Images" ;;
        pdf|doc|docx|txt|md|odt|xls|xlsx|csv|ppt|pptx)
            dest="$TARGET/Documents" ;;
        mp4|mkv|avi|mov|wmv|flv|webm)
            dest="$TARGET/Videos" ;;
        mp3|wav|flac|aac|ogg|m4a)
            dest="$TARGET/Audio" ;;
        zip|tar|gz|bz2|xz|rar|7z)
            dest="$TARGET/Archives" ;;
        sh|py|js|ts|rb|go|rs|c|cpp|h|java)
            dest="$TARGET/Scripts" ;;
        *)
            dest="$TARGET/Other" ;;
    esac

    # Move the file
    mv "$file" "$dest/"
    echo "  ✓ $filename → $(basename $dest)/"
    ((MOVED++))
done

echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "  Done! Moved $MOVED file(s)."
```

**Key concepts demonstrated:**
```
case "$extension" in    → Switch/match statement (like switch in other languages)
    jpg|jpeg|png)       → Match any of these values (| = OR)
        dest="...";;    → Double semicolon ends each case block
esac                    → "case" backwards — ends the case statement

${filename##*.}         → Parameter expansion: remove everything up to last dot
                          filename = "report.final.pdf" → extension = "pdf"

tr '[:upper:]' '[:lower:]'   → Convert uppercase to lowercase
                               Makes jpg and JPG both match "jpg"
```

---

## Project 4: Project Setup Script

**Goal:** Create a complete development project structure with one command.

**Why it matters:** This is the "Day 2 teaser" solved. And it's how real developers bootstrap projects — often with far more complex versions of this same concept.

```bash
#!/bin/bash
# ============================================
# Script: new_project.sh
# Purpose: Bootstrap a new development project
# Usage: ./new_project.sh <project_name> [type: web|python|general]
# ============================================

PROJECT_NAME=$1
PROJECT_TYPE=${2:-"general"}
BASE_DIR="$HOME/projects"

# --- Validate input ---
if [ -z "$PROJECT_NAME" ]; then
    echo "Error: Please provide a project name."
    echo "Usage: $0 <project_name> [web|python|general]"
    exit 1
fi

PROJECT_PATH="$BASE_DIR/$PROJECT_NAME"

if [ -d "$PROJECT_PATH" ]; then
    echo "Error: Project '$PROJECT_NAME' already exists at $PROJECT_PATH"
    exit 1
fi

echo "Creating project: $PROJECT_NAME (type: $PROJECT_TYPE)"
echo "Location: $PROJECT_PATH"

# --- Create base structure ---
mkdir -p "$PROJECT_PATH"/{src,tests,docs,scripts}

# --- Type-specific structure ---
case "$PROJECT_TYPE" in
    web)
        mkdir -p "$PROJECT_PATH"/src/{html,css,js,assets}
        touch "$PROJECT_PATH"/src/html/index.html
        touch "$PROJECT_PATH"/src/css/style.css
        touch "$PROJECT_PATH"/src/js/app.js
        echo "<!DOCTYPE html><html><head><title>$PROJECT_NAME</title></head><body><h1>$PROJECT_NAME</h1></body></html>" \
            > "$PROJECT_PATH"/src/html/index.html
        ;;
    python)
        mkdir -p "$PROJECT_PATH"/{src,tests,venv}
        touch "$PROJECT_PATH"/src/__init__.py
        touch "$PROJECT_PATH"/src/main.py
        touch "$PROJECT_PATH"/tests/__init__.py
        touch "$PROJECT_PATH"/requirements.txt
        echo "#!/usr/bin/env python3
def main():
    print('Hello from $PROJECT_NAME!')

if __name__ == '__main__':
    main()" > "$PROJECT_PATH"/src/main.py
        ;;
    general|*)
        touch "$PROJECT_PATH"/src/main.sh
        chmod +x "$PROJECT_PATH"/src/main.sh
        ;;
esac

# --- Create README ---
cat > "$PROJECT_PATH/README.md" << EOF
# $PROJECT_NAME

Created: $(date '+%Y-%m-%d')
Type: $PROJECT_TYPE
Author: $USER

## Description
[Add project description here]

## Getting Started
[Add setup instructions here]

## Project Structure
$(tree "$PROJECT_PATH" 2>/dev/null || find "$PROJECT_PATH" -type f)
EOF

# --- Initialize Git ---
cd "$PROJECT_PATH"
git init -q
echo ".DS_Store
__pycache__/
*.pyc
venv/
node_modules/
*.log" > .gitignore

git add .
git commit -q -m "Initial project structure for $PROJECT_NAME"

echo ""
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "  ✓ Project '$PROJECT_NAME' created!"
echo "  ✓ Git initialized with first commit"
echo ""
echo "  Get started:"
echo "    cd $PROJECT_PATH"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
```

**Usage:**
```bash
chmod +x new_project.sh
./new_project.sh mywebsite web
./new_project.sh dataanalyzer python
./new_project.sh toolbox general
```

---

---

# SECTION 8 — SSH AND REMOTE SYSTEMS

---

## 8.1 What Is SSH?

### The Analogy

Imagine you need to work inside a building on the other side of the world. You can't physically go there. But you have a secure, encrypted phone line that lets you sit at your desk at home and control a keyboard and screen in that distant building — as if you were physically there.

**That's SSH.** Secure Shell. A protocol that gives you a terminal session on any remote computer in the world, over any network, encrypted end-to-end.

```
SSH EXPLAINED
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  SSH = Secure Shell Protocol (not a shell itself — a transport)

  What it does:
  ✓ Encrypted terminal access to remote Linux systems
  ✓ Authentication via password OR cryptographic key pair
  ✓ File transfer (scp, sftp)
  ✓ Port tunneling (advanced — Day 4+ topic)

  Why it exists:
  Before SSH, Telnet was used — plain text, zero encryption.
  Passwords sent in clear text over the network.
  Anyone "sniffing" the network could see your password.
  SSH replaced Telnet entirely. Created in 1995 by Tatu Ylönen.

  Who uses it:
  Every developer who deploys to a server.
  Every DevOps engineer managing infrastructure.
  Every sysadmin on the planet.
  You, when you work with cloud servers (AWS, Google Cloud, Azure).
```

---

## 8.2 How SSH Authentication Works

```
TWO WAYS TO AUTHENTICATE WITH SSH:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

METHOD 1: PASSWORD AUTHENTICATION
  → Type username + password at login prompt
  → Simple but less secure
  → Can be brute-forced if exposed to internet
  → Used for learning, not production

METHOD 2: KEY-BASED AUTHENTICATION (industry standard)
  → You generate a KEY PAIR:
    Private key → stays on YOUR machine (never share this!)
    Public key  → copied to the remote server

  → HOW IT WORKS:
    Server: "Prove you have the private key for this public key"
    Your machine: Cryptographic proof (no password sent over network)
    Server: "Proof verified. Access granted."

  → Why it's better:
    ✓ No password to steal from network traffic
    ✓ Can't be brute-forced
    ✓ Scriptable (no interactive password prompt)
    ✓ One private key → access to many servers

KEY PAIR ANALOGY:
  Public key = A padlock you give to others
  Private key = The only key that opens that padlock
  You give your padlock (public key) to every server you want to access.
  Only your key (private key) opens them. You keep it safe. Always.
```

---

## 8.3 SSH Commands

### `ssh` — Connect to Remote System

**Syntax:**
```bash
ssh username@hostname_or_ip
ssh username@hostname_or_ip -p PORT    # Non-standard port
ssh -i ~/.ssh/my_key username@server   # Specify private key
```

**Examples:**
```bash
# Connect to a server
ssh alice@192.168.1.100

# Connect with specific key
ssh -i ~/.ssh/aws_key.pem ubuntu@ec2-1-2-3-4.amazonaws.com

# Connect with different port (default is 22)
ssh student@myserver.com -p 2222

# Run a single command on remote without interactive session
ssh alice@server "ls -la /var/www/"
ssh alice@server "df -h && free -h"

# Connect and immediately run a script
ssh alice@server "bash -s" < local_script.sh
```

**Generating SSH Keys:**
```bash
# Generate a key pair (run this on YOUR machine)
ssh-keygen -t ed25519 -C "your_email@example.com"

# What it creates:
ls ~/.ssh/
# id_ed25519        ← Your private key (NEVER SHARE)
# id_ed25519.pub    ← Your public key (safe to share)

# Copy public key to a remote server
ssh-copy-id username@remote_server

# Manually add public key to server's authorized_keys
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys
```

---

### `scp` — Secure Copy

**What it does:** Copies files between local and remote systems over SSH. Encrypted.

**Syntax:**
```bash
# Local to remote
scp local_file.txt username@server:/remote/path/

# Remote to local
scp username@server:/remote/file.txt ./local_destination/

# Copy entire directory
scp -r local_folder/ username@server:/remote/path/

# With specific key
scp -i ~/.ssh/key.pem file.txt ubuntu@server:/home/ubuntu/
```

**Examples:**
```bash
# Upload your script to a server
scp backup.sh alice@192.168.1.100:/home/alice/scripts/

# Download a log file from server
scp alice@server:/var/log/app.log ./logs/

# Upload entire project
scp -r ~/projects/webapp/ alice@server:/var/www/

# Download from AWS EC2
scp -i ~/.ssh/aws_key.pem ubuntu@ec2.amazonaws.com:/home/ubuntu/report.txt ./
```

---

## 8.4 SSH Config File — Working Like a Pro

```bash
# Create/edit ~/.ssh/config
nano ~/.ssh/config

# Add server shortcuts:
Host myserver
    HostName 192.168.1.100
    User alice
    Port 22
    IdentityFile ~/.ssh/id_ed25519

Host aws-prod
    HostName ec2-1-2-3-4.compute.amazonaws.com
    User ubuntu
    IdentityFile ~/.ssh/aws_prod.pem

Host aws-staging
    HostName ec2-5-6-7-8.compute.amazonaws.com
    User ubuntu
    IdentityFile ~/.ssh/aws_staging.pem
```

```bash
# Now connect with just:
ssh myserver          # Instead of: ssh alice@192.168.1.100
ssh aws-prod          # Instead of: ssh -i ~/.ssh/aws_prod.pem ubuntu@ec2-...
scp file.txt myserver:/home/alice/   # Works with shortcuts too
```

---

## 8.5 SSH Security Basics

```
SSH SECURITY RULES FOR BEGINNERS:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ✓ ALWAYS use key authentication, not passwords, for servers
  ✓ Private key permissions MUST be 600: chmod 600 ~/.ssh/id_ed25519
  ✓ .ssh directory permissions MUST be 700: chmod 700 ~/.ssh/
  ✓ Never put your private key on a server (only public keys)
  ✓ Use different keys for different servers (breach isolation)
  ✓ Disable root SSH login on servers you manage
  ✓ Change default port 22 on critical servers (basic hardening)
  ✓ Use ssh-agent to avoid retyping passphrase constantly

  IF SSH REFUSES YOUR KEY:
  The most common reason: wrong permissions on the key file.
  chmod 600 ~/.ssh/id_ed25519   → Fixes 90% of key permission issues
```

---

---

# SECTION 9 — INTRODUCTION TO GIT FROM LINUX TERMINAL

---

## 9.1 The Version Control Problem

### The Analogy

Imagine you're writing a novel. You save the file as:
- `novel.docx`
- `novel_v2.docx`
- `novel_v2_final.docx`
- `novel_v2_final_ACTUALLY_FINAL.docx`
- `novel_v2_final_REALLY_FINAL_USE_THIS_ONE.docx`

Every developer has done this. It's chaos.

Now multiply this by 10 developers all editing the same codebase simultaneously. Without a system, you'll overwrite each other's work, lose changes, and have no idea what changed or why.

**Git solves this entirely.**

```
WHAT GIT PROVIDES:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  VERSION CONTROL:
    Every change is saved as a "commit" — a snapshot in time.
    You can go back to ANY point in history instantly.
    You can see WHAT changed, WHO changed it, and WHY (commit message).

  COLLABORATION:
    Multiple developers work on separate "branches."
    Changes are merged intelligently.
    Conflicts are identified and resolved explicitly.

  BACKUP & DISTRIBUTION:
    The repository exists on every developer's machine.
    Push to GitHub/GitLab for central backup.
    Pull others' changes down to sync.

  PORTFOLIO:
    GitHub shows your commit history.
    Employers look at GitHub profiles.
    Your commits ARE your resume as a developer.
```

---

## 9.2 Git Mental Model — The Three Areas

```
GIT'S THREE AREAS — UNDERSTAND THIS FIRST:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  WORKING DIRECTORY    →    STAGING AREA    →    REPOSITORY
  (your files)              (index)               (history)

  Where you edit          Where you prepare       Where commits live
  your files              changes for commit      permanently

  ANALOGY:
  Working Directory = Writing a letter on your desk
  Staging Area      = Putting it in an addressed envelope
  Repository        = Dropping it in the mailbox (permanent)

  You decide EXACTLY which changes to include in each commit.
  This is why staging exists — fine-grained control.

  COMMANDS:
  edit file     → changes appear in Working Directory
  git add       → moves changes to Staging Area
  git commit    → moves staged changes to Repository (permanent snapshot)
  git log       → view history of all commits
```

---

## 9.3 Git Installation and Setup

```bash
# Install git (if not already installed)
sudo apt install git

# Verify
git --version
# git version 2.x.x

# REQUIRED FIRST-TIME SETUP:
# Git needs to know who you are for commit authorship
git config --global user.name "Your Full Name"
git config --global user.email "your.email@example.com"

# Optional but recommended:
git config --global core.editor nano        # Set default editor to nano
git config --global init.defaultBranch main  # Modern default branch name

# Verify your config
git config --list
```

---

## 9.4 Core Git Commands

### `git init`

**What it does:** Initializes a new Git repository in the current directory.

```bash
cd ~/projects/myapp
git init
# Initialized empty Git repository in /home/student/projects/myapp/.git/

ls -la
# You'll see a new .git/ hidden directory — the brain of Git
# All history, branches, config lives inside .git/
# WARNING: Deleting .git/ destroys all Git history for this project
```

---

### `git status`

**What it does:** Shows the current state of your working directory and staging area.

```bash
git status

# Output: (on a fresh repo with some files)
# On branch main
# No commits yet
#
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#         README.md
#         src/main.py
#         tests/
#
# nothing added to commit but untracked files present
```

**Run `git status` obsessively.** It tells you exactly what's happening at every step. When confused: `git status`.

---

### `git add`

**What it does:** Moves changes from the working directory to the staging area.

```bash
# Stage a specific file
git add README.md

# Stage multiple files
git add README.md src/main.py

# Stage all changes in current directory
git add .

# Stage all changes in the entire repo
git add -A

# Interactive staging (choose individual lines)
git add -p filename
```

```bash
# After git add, check the status
git status
# On branch main
# Changes to be committed:
#   (use "git restore --staged <file>..." to unstage)
#         new file:   README.md
#         new file:   src/main.py
```

---

### `git commit`

**What it does:** Creates a permanent snapshot of the staged changes.

```bash
# Commit with a message
git commit -m "Add initial project structure and README"

# Commit with a longer message (opens editor)
git commit

# Skip staging for tracked files (add + commit in one step)
git commit -am "Fix typo in README"
# WARNING: -a only works on already-tracked files, not new files
```

**How to write good commit messages:**
```
GOOD COMMIT MESSAGES:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  FORMAT: [verb] [what was changed] [why if not obvious]

  ✓ "Add user authentication middleware"
  ✓ "Fix null pointer error in payment processor"
  ✓ "Update README with installation instructions"
  ✓ "Remove deprecated API v1 endpoints"
  ✓ "Refactor database connection pooling for performance"

  ✗ "fix stuff"
  ✗ "update"
  ✗ "changes"
  ✗ "aaaaaa"
  ✗ "WIP"

  RULE: Your commit message should complete this sentence:
  "If applied, this commit will: ___________"
  "If applied, this commit will: Add user authentication middleware"
```

---

### `git log`

**What it does:** Shows the history of commits.

```bash
# Full log
git log

# Compact one-line format
git log --oneline

# Graphical view of branches
git log --oneline --graph --all

# Last 5 commits
git log -5

# Commits by a specific author
git log --author="Alice"

# Show what changed in each commit
git log -p
```

**Example output:**
```
$ git log --oneline
a3f8b21 (HEAD -> main) Add backup script with rotation
9c2e401 Add system info script with color output
3d1f8a5 Create project structure for scripts
b72a9c0 Initial commit with README
```

---

### `.gitignore` — Excluding Files

```bash
# Create a .gitignore file in your project root
nano .gitignore

# Common entries:
*.log              # All log files
*.tmp              # Temp files
__pycache__/       # Python cache
node_modules/      # Node.js dependencies (huge, never commit this)
.env               # Environment variables (NEVER commit passwords/keys)
*.pyc              # Python compiled files
.DS_Store          # macOS metadata files
venv/              # Python virtual environments
dist/              # Build output directories
.idea/             # IDE files
*.swp              # Vim swap files
```

---

## 9.5 Complete Git Workflow — From Zero to First Commit

```bash
# Full workflow, step by step:

# Step 1: Setup (one time only)
git config --global user.name "Student Name"
git config --global user.email "student@example.com"

# Step 2: Create and enter project
mkdir ~/projects/git_demo
cd ~/projects/git_demo

# Step 3: Initialize repository
git init

# Step 4: Create some files
echo "# Git Demo Project" > README.md
echo "print('Hello Git!')" > main.py
echo "*.log" > .gitignore

# Step 5: Check status (always do this)
git status

# Step 6: Stage all files
git add .
git status   # See the change in state

# Step 7: Make first commit
git commit -m "Initial commit: add README, main.py, and .gitignore"

# Step 8: Make a change
echo "print('Learning Git!')" >> main.py

# Step 9: See what changed
git diff     # Shows exact line-by-line changes

# Step 10: Stage and commit the change
git add main.py
git commit -m "Add learning message to main.py"

# Step 11: View history
git log --oneline
# 9d2f3a1 (HEAD -> main) Add learning message to main.py
# b4e7c12 Initial commit: add README, main.py, and .gitignore
```

---

---

# SECTION 10 — MODERN LINUX DEVELOPER WORKFLOW

---

## 10.1 How Linux Professionals Actually Work

```
A SENIOR DEVELOPER'S DAILY LINUX WORKFLOW:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  MORNING:
  • ssh into development server or open local terminal
  • git pull to get latest code changes
  • Check system health: htop, df -h, free -h
  • Review logs: tail -f /var/log/app.log

  DEVELOPMENT:
  • Write code in VS Code (with integrated terminal)
    or Vim/Neovim directly in terminal
  • Run tests: pytest, npm test, go test ./...
  • Commit frequently with meaningful messages
  • Use grep and find constantly for code navigation

  DEPLOYMENT:
  • git push to trigger CI/CD pipeline
  • SSH into server to monitor deployment
  • Run deployment scripts
  • Verify with curl, ss -tuln, systemctl status

  AUTOMATION:
  • Bash scripts for repetitive tasks
  • Cron jobs for scheduled automation
  • Makefiles for project-level commands
  • Docker for environment consistency
```

---

## 10.2 Essential Productivity Tools — Power Commands

```bash
# grep — Search through file content
grep "error" /var/log/app.log           # Find "error" in a file
grep -r "function main" ~/projects/    # Recursive search through directories
grep -i "warning" logfile.txt          # Case-insensitive search
grep -n "TODO" *.py                    # Show line numbers
grep -v "DEBUG" app.log               # Show lines that DON'T match

# find — Locate files by any criteria
find . -name "*.py"                    # Find all Python files
find . -name "*.log" -mtime +7        # Logs older than 7 days
find /home -user alice                 # Files owned by alice
find . -size +10M                      # Files larger than 10 MB
find . -type d -name "node_modules"    # Find node_modules directories

# Pipes — The Linux superpower (chain commands)
ps aux | grep python | grep -v grep    # Find python processes
cat access.log | grep "404" | wc -l   # Count 404 errors in log
ls -la | grep "^d"                     # List only directories
history | grep "git commit"            # Find past git commit commands

# Redirection
command > output.txt          # Write stdout to file (overwrite)
command >> output.txt         # Append stdout to file
command 2> errors.txt         # Write stderr to file
command > output.txt 2>&1     # Write both stdout and stderr to file
command 2>/dev/null           # Discard errors (send to void)
command < input.txt           # Use file as stdin

# wc — Word Count (also counts lines and bytes)
wc -l filename.txt     # Count lines
wc -w filename.txt     # Count words
ls | wc -l             # Count files in directory

# sort and uniq
cat data.txt | sort                  # Sort lines alphabetically
cat data.txt | sort -n               # Sort numerically
cat data.txt | sort | uniq           # Remove duplicate lines
cat data.txt | sort | uniq -c       # Count occurrences of each line

# awk — Text processing power tool
ps aux | awk '{print $1, $2, $11}'  # Print columns 1, 2, 11
awk '{sum += $3} END {print sum}' data.txt  # Sum column 3
awk -F: '{print $1}' /etc/passwd    # Print usernames (split on :)

# cut — Extract columns from text
cut -d: -f1 /etc/passwd             # First field, colon delimiter
cut -d, -f2,4 data.csv             # Columns 2 and 4 from CSV
```

---

## 10.3 Where Linux Lives in the Industry

```
LINUX IN THE PROFESSIONAL WORLD
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  DOMAIN                WHAT LINUX DOES THERE         TOOLS YOU'LL USE
  ────────────────────  ───────────────────────────   ─────────────────────────
  Cloud / AWS           Virtually all EC2 instances   ssh, bash, systemd, cron
  (GCP, Azure)          run Linux. Infra-as-code.    docker, terraform, ansible

  DevOps / SRE          CI/CD pipelines, deployment   git, bash scripts, docker,
                        automation, monitoring         kubernetes, prometheus

  Web Development       Every web server runs Linux   nginx, apache, node, python
                        nginx, Apache, Node.js         gunicorn, PM2, systemd

  Data Science / AI     Training environments,        python, conda, jupyter,
                        GPU clusters, data pipelines  CUDA, slurm, bash

  Cybersecurity         Pentesting, forensics,        kali linux, nmap, wireshark
                        incident response, firewalls   iptables, tcpdump, metasploit

  Embedded / IoT        Linux runs in:                 cross-compilation, GPIO
                        routers, smart TVs, cars,      tools, device trees,
                        industrial systems, space      kernel modules

  Software Engineering  Local dev environment,         git, docker, make, gcc
                        build systems, testing          cmake, gdb, valgrind

  Database Engineering  PostgreSQL, MySQL, MongoDB,    systemctl, cron, bash
                        Redis — all typically on Linux psql, mysqldump, mongodump
```

---

## 10.4 Terminal Productivity — Working Faster

```bash
# Keyboard shortcuts that change your life:
# (These work in any bash terminal)

# Navigation:
Ctrl+A     # Move to beginning of line
Ctrl+E     # Move to end of line
Ctrl+W     # Delete word before cursor
Ctrl+U     # Delete from cursor to beginning
Ctrl+K     # Delete from cursor to end
Ctrl+L     # Clear screen
Ctrl+R     # Reverse history search (type to search past commands)
Alt+.      # Paste last argument of previous command

# History:
history             # Show all previous commands
!42                 # Run command number 42 from history
!!                  # Run last command again
!git                # Run last command starting with "git"
history | grep ssh  # Search history for ssh commands

# Aliases — create your own commands:
alias ll='ls -la'
alias gs='git status'
alias gc='git commit'
alias update='sudo apt update && sudo apt upgrade -y'
alias myip='ip addr show | grep "inet " | grep -v 127'

# Add aliases permanently:
echo "alias ll='ls -la'" >> ~/.bashrc
echo "alias gs='git status'" >> ~/.bashrc
source ~/.bashrc     # Reload config
```

---

---

# SECTION 11 — FINAL HANDS-ON LAB

---

## Lab: "The Complete Linux Engineer Challenge"

**Objective:** Apply everything from Days 1, 2, and 3 in one integrated workflow.

**Time:** 15 minutes
**Format:** Independent challenge with instructor walking the room

---

### THE SCENARIO

*"You've been hired as a junior Linux developer. On your first day, you need to:*
*1. Set up your development environment*
*2. Write an automation script*
*3. Track your work with Git*
*4. Prove you understand the system you're working on"*

---

### CHALLENGE TASKS

```bash
# ══════════════════════════════════════════════════════
# TASK 1: Environment Setup (3 minutes)
# ══════════════════════════════════════════════════════

# 1.1 Create your developer workspace
mkdir -p ~/dev_workspace/{projects,scripts,backups,logs}
cd ~/dev_workspace
ls -la   # Confirm structure

# 1.2 Initialize it as a Git repository
git init

# 1.3 Create a README with your info
cat > README.md << EOF
# My Linux Development Workspace

Developer: $(whoami)
Created: $(date '+%Y-%m-%d')
System: $(uname -sr)
Shell: $SHELL
EOF

cat README.md   # Verify content

# ══════════════════════════════════════════════════════
# TASK 2: Write Your Script (5 minutes)
# ══════════════════════════════════════════════════════

# 2.1 Create a "daily check" script
nano scripts/daily_check.sh
```

Students write this script:

```bash
#!/bin/bash
# daily_check.sh — morning system check

echo "═══════════════════════════════════"
echo "  DAILY SYSTEM CHECK"
echo "  $(date '+%A %B %d, %Y')"
echo "═══════════════════════════════════"

echo ""
echo "▸ User:     $(whoami)"
echo "▸ Hostname: $(hostname)"
echo "▸ Uptime:   $(uptime -p)"
echo "▸ Local IP: $(hostname -I | awk '{print $1}')"

echo ""
echo "▸ Disk Usage:"
df -h / | awk 'NR==2 {printf "  Used: %s / %s (%s)\n", $3, $2, $5}'

echo ""
echo "▸ Memory:"
free -h | awk '/Mem:/{printf "  Used: %s / %s\n", $3, $2}'

echo ""
echo "▸ Internet:"
if ping -c 1 8.8.8.8 &>/dev/null; then
    echo "  Connected ✓"
else
    echo "  Offline ✗"
fi

echo ""
echo "▸ Recent scripts in ~/dev_workspace/scripts:"
ls -lt ~/dev_workspace/scripts/ | head -5

echo ""
echo "═══════════════════════════════════"
echo "  Check complete. Have a great day!"
echo "═══════════════════════════════════"
```

```bash
# Back in terminal:
chmod +x scripts/daily_check.sh
./scripts/daily_check.sh
```

```bash
# ══════════════════════════════════════════════════════
# TASK 3: Git Workflow (4 minutes)
# ══════════════════════════════════════════════════════

# 3.1 Check Git status
git status   # See untracked files

# 3.2 Create .gitignore
echo "*.log
backups/
*.tmp" > .gitignore

# 3.3 Stage everything
git add .
git status   # See staged files

# 3.4 Make first commit
git commit -m "Add daily check script and workspace README"

# 3.5 Make a small improvement to the script
echo "echo 'Script by: $USER'" >> scripts/daily_check.sh

# 3.6 Stage and commit the improvement
git add scripts/daily_check.sh
git commit -m "Add author attribution to daily check script"

# 3.7 View your history
git log --oneline
# 2 commits should appear

# ══════════════════════════════════════════════════════
# TASK 4: Prove System Knowledge (3 minutes)
# ══════════════════════════════════════════════════════

# 4.1 Permission verification
ls -la scripts/daily_check.sh   # Should show -rwxr-xr-x

# 4.2 Process check
ps aux | grep bash | grep -v grep

# 4.3 Network verification
ping -c 2 8.8.8.8

# 4.4 Package check
apt list --installed 2>/dev/null | wc -l
echo "That many packages on this system!"

# 4.5 Final: run your script one more time
./scripts/daily_check.sh
```

---

### Lab Completion Badge Criteria

```
COMPLETION CHECKLIST:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ✓ ~/dev_workspace/ structure exists with 4 subdirectories
  ✓ README.md contains your username and date
  ✓ daily_check.sh exists and is executable (chmod 755+)
  ✓ Script runs without errors and shows real system info
  ✓ Git repo initialized with at least 2 commits
  ✓ git log shows meaningful commit messages
  ✓ .gitignore excludes backups/ and *.log
  ✓ git status shows "nothing to commit, working tree clean"

  BONUS CHALLENGES (for fast finishers):
  ★ Add a for loop to check multiple ping targets
  ★ Add color to your script output
  ★ Make the script accept a --help flag
  ★ Add a log file that records each run with timestamp
```

---

---

# SECTION 12 — COMMON BEGINNER MISTAKES

---

## Mistake 1: Script Runs as bash but Fails as ./

```bash
# This works:
bash myscript.sh

# This fails:
./myscript.sh
# bash: ./myscript.sh: Permission denied

# Cause: Missing execute permission
# Fix:
chmod +x myscript.sh
./myscript.sh    # Now works
```

---

## Mistake 2: Forgetting Spaces in Bash Syntax

```bash
# BROKEN CODE:
if [$name = "Alice"]; then    # No spaces around [ ]
if [ $name="Alice" ]; then    # No spaces around =
var =value                    # Space before =
var= value                    # Space after =

# CORRECT CODE:
if [ "$name" = "Alice" ]; then
var=value
```

---

## Mistake 3: Not Quoting Variables

```bash
# If filename has spaces: My File.txt
file="My File.txt"

rm $file         # WRONG: tries to delete "My" and "File.txt" separately
rm "$file"       # CORRECT: treats it as one filename

# RULE: Always quote variable references: "$variable"
# Exceptions: arithmetic $(( )), and when you WANT word splitting
```

---

## Mistake 4: Git Commit Without Context

```bash
# These commit messages help no one:
git commit -m "fix"
git commit -m "update"
git commit -m "changes"
git commit -m "stuff"

# These are useful:
git commit -m "Fix authentication bug causing 500 errors on login"
git commit -m "Update README with Docker installation steps"
git commit -m "Add input validation to user registration form"
```

---

## Mistake 5: Committing Sensitive Files

```bash
# These should NEVER be committed:
.env              # Contains database passwords, API keys
id_rsa            # SSH private key
*.pem             # Certificate private keys
config.local.php  # Local config with passwords
aws_credentials   # Cloud access keys

# RECOVERY (if you accidentally committed a secret):
# 1. Remove the file and commit
git rm --cached .env
git commit -m "Remove accidentally committed .env file"

# 2. Add to .gitignore IMMEDIATELY
echo ".env" >> .gitignore
git add .gitignore
git commit -m "Add .env to gitignore"

# 3. Rotate the exposed secret immediately
# (Assume it's compromised — change the password/key NOW)
```

---

## Mistake 6: SSH — "Too Many Authentication Failures"

```bash
# Cause: SSH agent has too many keys loaded, tries them all before right one

# Fix:
ssh -o "IdentitiesOnly yes" -i ~/.ssh/specific_key user@server

# Or add to ~/.ssh/config:
Host myserver
    IdentitiesOnly yes
    IdentityFile ~/.ssh/specific_key
```

---

## Mistake 7: Infinite Loops Without an Exit Condition

```bash
# DANGEROUS: This runs forever
while true; do
    do_something
done    # Never reaches this

# SAFE: Always have an exit condition
count=0
while true; do
    do_something
    ((count++))
    if [ $count -ge 10 ]; then
        break     # Exit the loop
    fi
done

# Or just use a finite loop:
for i in {1..10}; do
    do_something
done
```

---

---

# SECTION 13 — INTERACTIVE QUESTIONS

---

## Conceptual Questions

1. **The Automation Question:**
   *"You need to rename 500 image files from `IMG_001.jpg` to `photo_001.jpg`. How would you do this with a bash script? What commands would you use?"*
   *(Discussion: for loop + mv command with string manipulation)*

2. **The Git Question:**
   *"A teammate says 'just force push to fix the conflict.' Why is force pushing to main branch one of the most dangerous things you can do with Git?"*
   *(Answer: It rewrites history, potentially destroying other people's committed work permanently)*

3. **The SSH Question:**
   *"Your private SSH key file has permissions of 777. SSH refuses to use it. Why? What does this tell you about Linux's security model?"*
   *(Answer: SSH refuses keys that others can read — security risk. Fix: chmod 600 ~/.ssh/id_rsa)*

4. **The Scripting Question:**
   *"What's the difference between these two lines in a script?"*
   ```bash
   result=$(ls -la)
   result=ls -la
   ```
   *(Answer: First captures command output. Second tries to run `result=ls` with argument `-la` — fails.)*

---

## Debugging Challenges

**Challenge 1:** This script has 3 bugs. Find and fix them:
```bash
#!/bin/bash
name = "Alice"
if [$name = "Alice"]; then
    echo "Hello $Name!"
fi
```

**Answers:**
- `name = "Alice"` → `name="Alice"` (no spaces around =)
- `[$name` → `[ "$name"` (space after [, quote the variable)
- `$Name` → `$name` (case-sensitive — Name ≠ name)

**Challenge 2:** What happens when you run:
```bash
for i in {1..3}; do
    echo "File $i"
    touch "file_$i.txt"
done
ls -la
```
*(Creates file_1.txt, file_2.txt, file_3.txt — understand the output)*

---

## Discussion Prompts

1. *"You're building a web scraper that runs every hour and saves data to a file. Which tools and concepts from this workshop would you combine to build it?"*

2. *"If Git tracks every change ever made to your code, what does that mean for a security audit? What's the value of good commit messages in a professional codebase?"*

3. *"As AI tools like GitHub Copilot become more common, why does understanding the underlying Linux system become MORE important, not less?"*

---

---

# SECTION 14 — COMPLETE 3-DAY RECAP

---

## The Journey You Just Completed

```
THREE-DAY PROGRESSION MAP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  DAY 1 — "From Zero to Terminal"
  ─────────────────────────────────────────────────────────
  Conceptual:  OS architecture, kernel, processes, memory,
               filesystem, CLI vs GUI, Linux history, distributions

  Practical:   pwd, ls, cd, mkdir, rmdir, touch, cp, mv, rm,
               clear, cat, echo, nano

  Built:       Complete web project folder structure from terminal

  Mindset shift: "The terminal is not scary" → "The terminal is power"

  ─────────────────────────────────────────────────────────

  DAY 2 — "Taking Control"
  ─────────────────────────────────────────────────────────
  Conceptual:  Multi-user security model, principle of least privilege,
               permission matrix, package ecosystems, process lifecycle,
               network topology and protocols

  Practical:   whoami, id, groups, sudo, passwd, useradd, userdel,
               chmod, chown, apt (update/install/remove/search),
               ps, top, htop, kill, pkill, jobs, fg, bg,
               ping, ip addr, curl, wget, ss

  Built:       Full sysadmin lab — users, permissions, packages,
               monitoring, network verification

  Mindset shift: "Linux user" → "Linux operator"

  ─────────────────────────────────────────────────────────

  DAY 3 — "Automate Everything"
  ─────────────────────────────────────────────────────────
  Conceptual:  Automation philosophy, scripting as programming,
               version control theory, remote systems model,
               professional Linux engineering landscape

  Practical:   Bash scripting (variables, input/output, control flow,
               functions, command substitution), SSH (keygen, scp),
               Git (init, add, commit, log, .gitignore),
               grep, find, pipes, redirection, aliases

  Built:       4 automation scripts + complete Git-tracked workspace
               + integrated capstone lab

  Mindset shift: "Linux operator" → "Linux engineer"
```

---

## What You Can Now Do

```
YOUR LINUX ENGINEERING CAPABILITIES (POST-WORKSHOP):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ✓ Navigate any Linux system from the command line
  ✓ Understand and manage file permissions correctly
  ✓ Create and manage user accounts and groups
  ✓ Install and manage software using package managers
  ✓ Monitor system resources and manage processes
  ✓ Check and diagnose network connectivity
  ✓ Write Bash scripts with variables, loops, and conditionals
  ✓ Automate repetitive tasks with scripts
  ✓ Connect to remote systems using SSH
  ✓ Track code changes with Git
  ✓ Set up a development environment from scratch
  ✓ Read and write the most common Linux configurations
  ✓ Search and filter text with grep, awk, and pipes
  ✓ Understand the Linux security model fundamentally

  MOST IMPORTANTLY:
  ✓ You know HOW to keep learning
  ✓ You have the vocabulary to search for answers
  ✓ You're not afraid of the terminal anymore
  ✓ You understand WHY Linux works the way it does
```

---

---

# SECTION 15 — CONTINUATION ROADMAP

---

## Your Linux Learning Journey

```
THE LINUX MASTERY ROADMAP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  YOU ARE HERE
       │
  ─────┴──────────────────────────────────────────────────
  LEVEL: COMPETENT BEGINNER
  You: navigate, script basics, git basics, SSH basics
  ─────────────────────────────────────────────────────────
       │
       ▼
  NEXT 2-4 WEEKS: Consolidation
  • Practice daily — use Linux as your main development OS
  • Complete all homework exercises from all 3 days
  • Write one new Bash script per day (small ones count!)
  • Read man pages for commands you use
  • Join a Linux community (see Section 16)
  ─────────────────────────────────────────────────────────
       │
       ▼
  NEXT 1-2 MONTHS: Intermediate Linux
  • Advanced Bash: arrays, string manipulation, regex
  • Vim or Neovim: the terminal editor mastery
  • systemd: managing services professionally
  • cron: scheduling automated tasks
  • Regular expressions (regex): pattern matching power
  • tmux: terminal multiplexer (multiple sessions)
  • Advanced Git: branching, merging, rebasing, GitHub
  ─────────────────────────────────────────────────────────
       │
       ▼
  THEN CHOOSE YOUR PATH:
```

---

### Path 1: DevOps / Cloud Engineering

```
DEVOPS PATH:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  STAGE 1: Infrastructure Basics
    Docker         → Containers: package apps with dependencies
    Docker Compose → Run multi-container applications
    Git + GitHub   → Branching, pull requests, team workflows
    Networking     → TCP/IP deeply, DNS, HTTP, TLS/SSL

  STAGE 2: Cloud Platforms
    AWS / GCP / Azure  → Choose one, get certified
    EC2, S3, RDS, VPC  → Core cloud services
    IAM                → Cloud identity and access management

  STAGE 3: Automation at Scale
    Ansible    → Configuration management (push scripts to many servers)
    Terraform  → Infrastructure as code (define servers in files)
    Kubernetes → Container orchestration at scale

  STAGE 4: CI/CD and Monitoring
    GitHub Actions / GitLab CI → Automated testing and deployment
    Prometheus + Grafana        → Metrics and monitoring
    ELK Stack                   → Logging and search

  CERTIFICATION PATH:
    Linux Professional Institute Certification (LPIC-1)
    AWS Certified Cloud Practitioner → Solutions Architect
    Docker Certified Associate
    Kubernetes CKA (Certified Kubernetes Administrator)
```

---

### Path 2: Cybersecurity / Linux Security

```
CYBERSECURITY PATH:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  STAGE 1: Security Fundamentals
    Linux permissions advanced → SUID, SGID, sticky bit, ACLs
    Firewall: ufw and iptables → packet filtering
    SELinux / AppArmor         → mandatory access control
    Log analysis               → grep, awk through log files

  STAGE 2: Networking Security
    Wireshark     → Packet capture and analysis
    nmap          → Network scanning and discovery
    tcpdump       → Command-line packet capture
    OpenSSL       → Certificates and encryption

  STAGE 3: Offensive Security
    Kali Linux    → The hacker's distribution
    Metasploit    → Exploit framework
    Burp Suite    → Web app security testing
    CTF Challenges → Capture the Flag competitions

  STAGE 4: Defensive Security
    SIEM systems         → Security information and event management
    Incident response    → How to handle breaches
    Hardening scripts    → Automating security baseline

  CERTIFICATION PATH:
    CompTIA Linux+
    CompTIA Security+
    Offensive Security OSCP (most respected pentesting cert)
    SANS GIAC certifications
```

---

### Path 3: Software Engineering with Linux

```
SOFTWARE ENGINEERING PATH:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  STAGE 1: Development Environment Mastery
    Vim/Neovim      → Terminal editor productivity
    tmux            → Multiple panes and sessions
    git advanced    → Rebasing, cherry-pick, bisect, stash
    Make/CMake      → Build system automation
    gdb             → Command-line debugging

  STAGE 2: Programming on Linux
    Python          → Scripting, automation, data, web (Django/FastAPI)
    Compiled langs  → C, Go, Rust — how they interact with the OS
    Database CLI    → psql, mysql, redis-cli
    API development → curl, httpie for testing

  STAGE 3: Web Server Ecosystem
    Nginx / Apache  → Web server configuration
    Let's Encrypt   → TLS certificates
    Gunicorn/uWSGI  → Python app servers
    systemd units   → Running apps as services

  STAGE 4: Containers and Scale
    Docker          → Build images, write Dockerfiles
    Docker Compose  → Local microservices development
    Kubernetes      → When you outgrow single servers
```

---

### Path 4: AI / Machine Learning Infrastructure

```
AI/ML LINUX PATH:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  STAGE 1: Python Environment Mastery
    virtualenv / conda   → Python environment isolation
    pip / poetry         → Package management for Python
    Jupyter notebooks    → Interactive data science

  STAGE 2: GPU and Compute
    CUDA / ROCm          → GPU computing on Linux
    NVIDIA drivers       → GPU driver management in Linux
    nvidia-smi           → GPU monitoring (like htop for GPUs)

  STAGE 3: ML Infrastructure
    Docker + CUDA        → Containerized GPU workloads
    Slurm                → HPC cluster job scheduling
    MLflow               → Experiment tracking
    DVC                  → Data version control

  STAGE 4: Cloud AI
    AWS SageMaker        → Managed ML training
    Google Vertex AI     → Google's ML platform
    GPU spot instances   → Cost-effective training
```

---

## Immediate Next Steps (This Week)

```
YOUR HOMEWORK FOR THE NEXT 7 DAYS:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  DAY 1 (Tomorrow):
    • Review all Day 3 scripts — understand every line
    • Add color output to your daily_check.sh script
    • Push your dev_workspace to GitHub (create free account)

  DAY 2-3:
    • Learn Vim basics: run 'vimtutor' in your terminal (30 min tutorial)
    • Set up a cron job to run your daily_check.sh at 9am every day

  DAY 4-5:
    • Write a script that monitors disk usage and alerts if > 80%
    • Learn git branching: create a branch, make changes, merge it

  DAY 6-7:
    • Complete OverTheWire: Bandit (beginner Linux security CTF)
    • Start one resource from Section 16 below

  THE ONE RULE:
  Use the terminal every single day.
  Even for small things. Even for 15 minutes.
  Consistency beats intensity for skill building.
```

---

---

# SECTION 16 — RESOURCES

---

## Books (Ordered by Difficulty)

```
BEGINNER:
  "The Linux Command Line" by William Shotts
  → FREE online at linuxcommand.org — comprehensive, excellent
  → THE book for everyone in this workshop. Start here.

  "Learning the Bash Shell" by Cameron Newham
  → Deep dive into bash scripting
  → Perfect follow-up to this workshop

INTERMEDIATE:
  "Linux Bible" by Christopher Negus
  → Comprehensive reference for all aspects of Linux
  → Good for sysadmin topics: services, storage, networking

  "The Practice of System and Network Administration" by Limoncelli et al.
  → How professional sysadmins actually think and work
  → More philosophy and workflow than commands

ADVANCED:
  "Advanced Bash-Scripting Guide" by Mendel Cooper
  → Free online — the definitive bash reference
  → Referenced by professionals constantly

  "Linux System Programming" by Robert Love
  → System calls, kernel interaction, low-level Linux
  → For those who want to understand the kernel deeply

  "The Linux Programming Interface" by Michael Kerrisk
  → The bible of Linux system programming
  → 1,500 pages of authoritative detail
```

---

## Websites and Online Platforms

```
LEARNING PLATFORMS:
  linuxcommand.org        → Free, comprehensive Linux command tutorial
  overthewire.org/bandit  → Gamified Linux security challenges (perfect for beginners)
  cmdchallenge.com        → One-liner command challenges
  explainshell.com        → Paste any command, get a visual breakdown
  tldr.sh                 → Simplified man pages with examples
  devhints.io             → Cheat sheets for bash, git, vim, and more
  learnshell.io           → Interactive browser-based shell learning

REFERENCE:
  man7.org               → Linux man pages online
  tldp.org               → Linux Documentation Project (comprehensive)
  shellcheck.net         → Online bash script linter — catches mistakes
  regex101.com           → Interactive regular expression tester

PRACTICE ENVIRONMENTS:
  https://replit.com     → Free Linux environments in browser
  https://play.instruqt.com → Interactive Linux scenarios
  killercoda.com         → Free interactive Linux/Kubernetes scenarios
  https://labs.play-with-docker.com → Free Docker playground
```

---

## YouTube Channels

```
CHANNELS FOR LINUX LEARNERS:
  NetworkChuck           → Entertaining, practical, beginner-friendly
                           Great for Linux, networking, cybersecurity
                           youtube.com/@NetworkChuck

  The Linux Experiment   → Daily Linux news, distro reviews, workflows
                           youtube.com/@TheLinuxExperiment

  LearnLinuxTV           → Tutorials, server setup, sysadmin workflows
                           youtube.com/@LearnLinuxTV

  Chris Titus Tech       → Linux desktop, scripting, productivity
                           youtube.com/@ChrisTitusTech

  DorianDotSlash         → Minimalist Linux, scripting focus
                           youtube.com/@DorianDotSlash

  Wolfgang's Channel     → Advanced Linux, server builds, self-hosting
                           youtube.com/@WolfgangsChannel

  LiveOverflow           → Cybersecurity, CTF, Linux exploitation
                           youtube.com/@LiveOverflow

  Fireship               → Short, fast, modern web/dev technology
  (for web devs)           Great "100 seconds" explainers
                           youtube.com/@Fireship
```

---

## Practice Platforms and CTF

```
HANDS-ON PRACTICE:
  OverTheWire: Bandit   → overthewire.org/wargames/bandit
                          Level 0-34 SSH/Linux challenges
                          THE best beginner Linux security practice

  HackTheBox            → hackthebox.com
                          CTF and machine pentesting
                          Intermediate to advanced

  TryHackMe             → tryhackme.com
                          Guided cybersecurity learning paths
                          More beginner-friendly than HackTheBox

  PicoCTF               → picoctf.org
                          CTF for students (Carnegie Mellon)
                          Excellent beginner challenges

  VulnHub               → vulnhub.com
                          Downloadable vulnerable VMs to practice on

  LeetCode (Bash)       → leetcode.com/problemset/shell/
                          Bash scripting challenges
```

---

## Linux Communities

```
ONLINE COMMUNITIES:
  reddit.com/r/linux          → General Linux discussion
  reddit.com/r/linuxquestions → Best place for beginner help
  reddit.com/r/linux4noobs    → Specifically for beginners
  reddit.com/r/commandline    → Terminal power users
  reddit.com/r/bash           → Bash scripting help and discussion

  Discord:
  • The Programmer's Hangout  → Large dev community, Linux channels
  • Linux Hackers             → Linux-focused server
  • Bash Scripting            → Bash-specific help

  Stack Exchange:
  unix.stackexchange.com      → THE reference for Linux/Unix questions
  askubuntu.com               → Ubuntu-specific questions
  superuser.com               → General power user questions

  REAL COMMUNITIES:
  Local Linux User Groups (LUGs) → meetup.com → search "Linux"
  Open Source conferences        → FOSDEM, LinuxConf, All Systems Go
  GitHub                         → Contribute to open source projects
```

---

---

# SECTION 17 — INSTRUCTOR NOTES

---

## Pacing Guide

```
DAY 3 TIMING REALITY:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  MODULE                     PLANNED  RISK       STRATEGY
  ─────────────────────────  ───────  ─────────  ────────────────────────────
  Opening + Recap            18 min   Low        Cap the warm-up at 10 min
  Bash Fundamentals          20 min   Medium     Variables are fast.
                                                 Command substitution is slow.
  Control Flow               22 min   HIGH       For loops click. While loops
                                                 confuse. Budget extra time.
  Automation Projects        20 min   Medium     Do sysinfo.sh and backup.sh
                                                 live. organize.sh as reading.
  SSH                        10 min   Low        Conceptual only — no live
                                                 remote server needed.
  Git                        15 min   Medium     Students type slower than
                                                 you think. Keep typing live.
  Final Lab + Closing        15 min   Low        This is their big win moment.
                                                 Don't rush the finish.

  IF RUNNING 10 MIN BEHIND:
  → Skip organize.sh project (assign as homework)
  → Do git log --oneline only, skip git diff
  → Compress the roadmap section to 3 minutes
```

---

## Where Students Struggle Most on Day 3

```
STRUGGLE 1: Bash Quoting (HIGH IMPACT)
  ─────────────────────────────────────────────────────
  Symptom: Variables not expanding or word splitting breaking things
  Fix: Write ONE rule on the board: "Always quote $variables"
       Then every time someone has a bug: "Did you quote it?"
  Key demo: Show what happens with and without quotes on a var
             that contains a space — makes it viscerally real.

STRUGGLE 2: $() vs $variable (MEDIUM)
  ─────────────────────────────────────────────────────
  Symptom: Confusion between command substitution and variable recall
  Fix: The analogy — $var reads a box you already filled.
       $(cmd) runs something and reads its output.
       Show both side by side on screen.

STRUGGLE 3: If-statement spacing (HIGH)
  ─────────────────────────────────────────────────────
  Symptom: "unexpected end of file" or "[: command not found"
  Fix: Write the template on the whiteboard and don't erase it.
       Point back to it constantly.
       if [ SPACE condition SPACE ]; then

STRUGGLE 4: Git status confusion (MEDIUM)
  ─────────────────────────────────────────────────────
  Symptom: "Why does it say untracked? I just edited it!"
  Fix: The 3-area diagram on whiteboard. Make them draw it themselves.
       "git add moves from desk → envelope. git commit → mailbox."
       Run git status after EVERY operation in the demo.

STRUGGLE 5: SSH conceptual (LOW impact, HIGH curiosity)
  ─────────────────────────────────────────────────────
  Symptom: "How does the key pair actually work mathematically?"
  Answer: "Public key encryption — a valid curiosity but a 45-minute
           detour. After class: google 'asymmetric encryption explained'.
           For now: trust the padlock analogy and move on."
```

---

## Engagement Tips for Day 3

**1. The live coding mindset:**
Never copy-paste during demos. Type everything live, in real time. Make typos. Debug them out loud. *"See how I forgot the semicolon? Let me read the error message..."* This is how students learn debugging instincts.

**2. The "pair debug" technique:**
When a student has a bug, instead of telling them the answer:
- Ask: "What does the error message say?"
- Ask: "What did you expect to happen?"
- Ask: "What actually happened?"
- Ask: "What's different between those two?"
Usually they solve it themselves in 60 seconds. Better retention than being told.

**3. The graduation moment:**
When the final lab is complete and students run `./daily_check.sh`, make it feel significant. *"That script you just wrote — it works. You wrote a real program, committed it to Git, and it runs on Linux. That's not beginner stuff. That's what developers actually do."*

**4. The "what would you automate?" question:**
At the end of the scripting section, ask the class: *"What task in your life — on your computer or at work — would you automate if you could? Think about it. Seriously."* Give 30 seconds of silence. Then take 3 answers. Those answers become homework motivation.

**5. The momentum close:**
End with the roadmap, but make it feel achievable, not overwhelming. *"You know what's on this roadmap? Things you now have the foundation for. Kubernetes is just orchestrating Linux processes you understand. Docker is just packaged Linux environments. SSH to cloud servers? You just learned SSH."*

---

## Suggested Live Demo Flow

```
LIVE DEMO SEQUENCE (Day 3 in order):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

DEMO 1 (Opening):
  → Show the Day 2 teaser one-liner again
  → After 2 hours: "Let's decode this"
  → find . -name "*.log" -mtime +7 -exec gzip {} \;
  → Break it apart piece by piece (don't run yet — save for end)

DEMO 2 (First Script):
  → Write hello.sh live, character by character
  → chmod +x, ./hello.sh
  → Add echo $USER and $(date) — "watch it become dynamic"

DEMO 3 (Variables):
  → Show name="Alice", $name vs ${name} difference
  → Deliberately trigger word splitting bug, fix with quotes

DEMO 4 (Control Flow):
  → Write if statement with wrong spacing → show error
  → Fix it → run again
  → "Bash error messages are cryptic but fixable."

DEMO 5 (sysinfo.sh):
  → Type key sections live, paste color codes
  → Run it — the colorful output always gets a reaction
  → "This is now yours. Take it, make it your own."

DEMO 6 (Git):
  → From scratch: mkdir → git init → create files
  → git status (empty), git add, git status (staged)
  → git commit → git log --oneline
  → Make a change → git diff → git add → git commit
  → "Two commits. You have a history now."

DEMO 7 (Final Teaser):
  → Return to the one-liner from Demo 1
  → Decode each piece using what they now know
  → find = search files, -name = filter by name,
     -mtime +7 = older than 7 days,
     -exec = run command on each result,
     gzip = compress the file
  → "Three hours ago this was magic. Now you can write this."
```

---

---

# SECTION 18 — CERTIFICATE & FINAL MESSAGE

---

## Workshop Completion Certificate

```
╔═══════════════════════════════════════════════════════════════╗
║                                                               ║
║         CERTIFICATE OF COMPLETION                             ║
║                                                               ║
║   Operating Systems & Practical Linux Mastery                 ║
║   3-Day Intensive Workshop                                     ║
║                                                               ║
║   This certifies that                                         ║
║                                                               ║
║   ___________________________________________________         ║
║                    [Student Name]                             ║
║                                                               ║
║   has successfully completed the 3-day workshop covering:     ║
║                                                               ║
║   ✓ Operating System Fundamentals & Linux Architecture        ║
║   ✓ Linux Users, Permissions & Security Model                 ║
║   ✓ Package Management & System Administration                ║
║   ✓ Process Management & System Monitoring                    ║
║   ✓ Linux Networking Basics                                   ║
║   ✓ Bash Shell Scripting & Automation                         ║
║   ✓ SSH & Remote System Access                                ║
║   ✓ Git Version Control from the Terminal                     ║
║   ✓ Professional Linux Developer Workflow                     ║
║                                                               ║
║   Date: ________________   Hours: 6 of intensive training     ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Final Message to Students

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  A MESSAGE FROM YOUR INSTRUCTOR
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Three days ago, you opened a terminal and it probably felt
like staring into a void.

Today, that void is home.

You understand what's happening when you type a command.
You know why Linux handles users and permissions the way it does.
You can read a process table, manage software, write scripts,
connect to remote servers, and version-control your work.

These are not beginner skills.
These are the foundation of modern software engineering.

The engineers who built the systems you use every day —
the ones at Amazon, Google, Netflix, SpaceX —
they started exactly where you are right now.
They sat in front of a terminal and felt what you felt.
The difference is they kept going.

Linux rewards patience and curiosity.
Every confusing error message is a lesson.
Every broken script is a debugging exercise.
Every fixed bug is a skill permanently learned.

The learning doesn't stop here. It accelerates.
Because now you have the language.

The terminal is not scary.
The terminal is power.
Use it every day.
Break things. Fix them. Build things.
Automate what bores you.
Explore what confuses you.

Welcome to the other side of that void.
Welcome to Linux engineering.

Now go build something.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

---

# SECTION 19 — PDF FORMATTING REFERENCE

---

## Suggested Slide Breakdown

```
SLIDE DECK STRUCTURE (Approx. 55-60 slides)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SECTION                    SLIDES    CONTENT
─────────────────────────  ────────  ──────────────────────────────────────
Title / Agenda             1-2       Day 3 title, the journey so far
Day 2 Recap                3-5       Permission refresh, warm-up exercises
Scripting Intro            6-9       Automation story, recipe analogy,
                                     philosophy, shebang explained
Bash Fundamentals          10-19     Variables, read, echo, comments,
                                     command substitution, exit codes,
                                     quoting rules, arguments ($1, $2, $#)
Control Flow               20-28     If/elif/else syntax + spacing rules,
                                     comparison operator table, for loop,
                                     while loop, arithmetic, functions
Automation Projects        29-38     4 complete project slides with code,
                                     walkthrough, usage, output examples
SSH                        39-43     Analogy, key pair concept diagram,
                                     ssh/scp commands, config file, security
Git                        44-51     Version control problem, 3-area diagram,
                                     setup, init/status/add/commit/log,
                                     .gitignore, good commit messages
Developer Workflow         52-55     Daily workflow, productivity commands,
                                     Linux in the industry table
Final Lab                  56-57     Lab scenario, checklist
Roadmap + Resources        58-60     Continuation paths, resource list
Closing / Certificate      61        Final message slide
```

---

## Suggested Whiteboard Diagrams

```
DIAGRAM 1: THE AUTOMATION MINDSET (draw at opening)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  MANUAL WORKFLOW:
  Task → Do it → Task → Do it → Task → Do it → ...
  (Error-prone, slow, forgotten, inconsistent)

  AUTOMATED WORKFLOW:
  Task → Write script ONCE → Run script forever
  (Consistent, fast, logged, never forgotten)

  TIME INVESTMENT: 2 hours to write script
  TIME SAVED: 45 min × 52 weeks = 39 hours/year


DIAGRAM 2: BASH SCRIPT STRUCTURE (draw before first script)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌─────────────────────────────────────────────────────┐
  │  Line 1:  #!/bin/bash      ← SHEBANG (must be first)│
  │  Line 2:  # Script name, purpose, author            │
  │           # This is a comment                       │
  │                                                     │
  │  Variables:  name="value"  (NO spaces around =)     │
  │  Use them:   $name or ${name}                       │
  │                                                     │
  │  Commands:   same as terminal, line by line         │
  │                                                     │
  │  End:        exit 0  (optional, signals success)    │
  └─────────────────────────────────────────────────────┘

  Execute: chmod +x script.sh → ./script.sh


DIAGRAM 3: GIT'S THREE AREAS (draw before git section)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌──────────────┐   git add   ┌──────────────┐  git commit ┌─────────────┐
  │   WORKING    │────────────▶│   STAGING    │────────────▶│  REPOSITORY │
  │  DIRECTORY   │             │    AREA      │             │  (History)  │
  │              │             │              │             │             │
  │  Your files  │             │  "Envelope"  │             │  Permanent  │
  │  (your desk) │             │  (addressed) │             │  snapshots  │
  └──────────────┘             └──────────────┘             └─────────────┘
                                                                    │
                                                              git log shows this


DIAGRAM 4: SSH KEY PAIR (draw during SSH section)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  YOUR MACHINE                         REMOTE SERVER
  ────────────                         ─────────────
  Private Key 🔑                       Public Key 🔒
  (NEVER share)                        (safe to share)
                    SSH connection
         ──────────────────────────────▶
                    "Prove you have the
                     private key for
                     this public key"
         ◀──────────────────────────────
                    Cryptographic proof
         ──────────────────────────────▶
                    "Access granted"
         ◀──────────────────────────────

  Analogy: Public key = padlock you give away
           Private key = only key that opens that padlock


DIAGRAM 5: THE LINUX LEARNING MOUNTAIN (draw at closing)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

           /\ Kernel Developer
          /  \
         /    \ Cloud Architect
        /──────\
       /        \ DevOps Engineer
      /──────────\
     /            \ Linux Sysadmin
    /──────────────\
   /                \ Bash Scripting
  /──────────────────\
 /                    \ ← YOU ARE HERE
/──────────────────────\
  Terminal + Permissions
  + Packages + Git + SSH
  (Days 1-2-3 complete!)
```

---

## Suggested Final Workshop Activities

```
CLOSING CEREMONY ACTIVITIES (last 5 minutes):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ACTIVITY 1: The "One Thing" Reflection
    Ask each student to complete this sentence out loud
    (one sentence max per person, no overthinking):
    "Before this workshop, I thought Linux was _____.
     Now I know it is _____."

  ACTIVITY 2: The Git Push Challenge
    Students who finish the lab early:
    → Create a free GitHub account
    → git remote add origin [their-github-url]
    → git push -u origin main
    → Show the class their commits are now LIVE on the internet
    (This moment — seeing their work on GitHub — is transformative)

  ACTIVITY 3: The Command Auction
    "If you could only keep 5 commands from everything we learned,
    which 5 would you choose and why?"
    Take answers, debate them, discuss.

  ACTIVITY 4: The Script Share
    2-3 volunteers show their daily_check.sh output on screen.
    Celebrate anything unique they added.
    "No two scripts look the same — that's the point of scripting."

  ACTIVITY 5: The Resource Pledge
    Everyone writes down ONE resource they'll start this week.
    (Book, YouTube channel, CTF, practice platform)
    "Show this to someone next to you. You're each other's accountability."
```

---

## Day 3 Quick Reference Card

*Print this for students:*

```
┌─────────────────────────────────────────────────────────────┐
│              DAY 3 COMMAND QUICK REFERENCE                  │
├───────────────────┬─────────────────────────────────────────┤
│ BASH SCRIPTING    │                                         │
│ #!/bin/bash       │ Shebang — first line of every script    │
│ var=value         │ Assign variable (NO spaces around =)    │
│ $var or ${var}    │ Use a variable                          │
│ read -p "?" var   │ Read user input with prompt             │
│ $(command)        │ Command substitution                    │
│ $1 $2 $#          │ Script arguments, argument count        │
│ $?                │ Exit code of last command               │
│ chmod +x file     │ Make script executable                  │
│ ./script.sh       │ Run script in current directory         │
├───────────────────┼─────────────────────────────────────────┤
│ CONTROL FLOW      │                                         │
│ if [ cond ]; then │ If statement (spaces inside [ ] !)      │
│ elif [ cond ]     │ Else if branch                          │
│ else              │ Default branch                          │
│ fi                │ End if block                            │
│ for x in list     │ For loop over list                      │
│ do / done         │ Loop body delimiters                    │
│ while [ cond ]    │ While loop                              │
│ break             │ Exit a loop                             │
│ $((expr))         │ Arithmetic expression                   │
│ -f file           │ File exists test                        │
│ -d dir            │ Directory exists test                   │
│ -z "$var"         │ Variable is empty                       │
│ -eq -ne -lt -gt   │ Integer comparisons                     │
├───────────────────┼─────────────────────────────────────────┤
│ SSH               │                                         │
│ ssh user@host     │ Connect to remote system                │
│ ssh -i key u@h    │ Connect with specific key               │
│ ssh-keygen        │ Generate SSH key pair                   │
│ ssh-copy-id u@h   │ Copy public key to server               │
│ scp file u@h:/path│ Copy file to remote                     │
│ scp u@h:/f ./     │ Copy file from remote                   │
│ scp -r dir/ u@h:/ │ Copy directory recursively              │
├───────────────────┼─────────────────────────────────────────┤
│ GIT               │                                         │
│ git config --glob │ Set global username/email               │
│ git init          │ Initialize new repository               │
│ git status        │ Show working tree state (use constantly)│
│ git add file      │ Stage a file                            │
│ git add .         │ Stage all changes                       │
│ git commit -m "…" │ Commit staged changes with message      │
│ git log --oneline │ View compact commit history             │
│ git diff          │ Show unstaged changes                   │
│ .gitignore        │ File listing paths Git should ignore    │
├───────────────────┼─────────────────────────────────────────┤
│ POWER COMMANDS    │                                         │
│ grep "text" file  │ Search file for text                    │
│ grep -r "t" dir/  │ Recursive search                        │
│ find . -name "*.x"│ Find files by name pattern              │
│ cmd1 | cmd2       │ Pipe: send output of cmd1 to cmd2       │
│ cmd > file.txt    │ Redirect output to file (overwrite)     │
│ cmd >> file.txt   │ Append output to file                   │
│ cmd 2>/dev/null   │ Discard error output                    │
│ history           │ Show command history                    │
│ Ctrl+R            │ Reverse search through history          │
│ alias x='cmd'     │ Create command shortcut                 │
└───────────────────┴─────────────────────────────────────────┘
```

---

---

*End of Day 3 Workshop Package*
*End of Complete 3-Day Workshop Series*

---

**Workshop Series:** Operating Systems and Practical Linux Mastery
**All 3 Days Complete:**
- Day 1: OS Fundamentals, Linux Introduction, Terminal Basics, Filesystem Navigation
- Day 2: Users, Permissions, Package Management, Processes, Networking
- Day 3: Bash Scripting, Automation, SSH, Git, Professional Linux Workflow

**Teaching Standard:** MIT / Stanford / Elite Bootcamp hybrid pedagogy
**Total Workshop Hours:** 6 hours of intensive, practical training
**Format:** Premium Workshop Handbook — PDF Export Ready

---

> *"You came in not knowing what a kernel was.*
> *You leave knowing how to automate it.*
> *That's not a small thing.*
> *That's the beginning of an engineering career."*
