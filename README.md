# TryHackMe-Linux-Fundamentals-Part-1.
My practical Linux Fundamentals Part 1 learning notes and write-up

TryHackMe – Linux Fundamentals Part 1

Platform: TryHackMe
Room: "Linux Fundamentals Part 1" (https://tryhackme.com/room/linuxfundamentalspart1)
Difficulty: Easy
Category: Linux Fundamentals / Cybersecurity
Status: Completed

---

1. Introduction

This write-up documents my learning experience while completing the Linux Fundamentals Part 1 room on TryHackMe.

The purpose of this room was to introduce me to the Linux operating system and help me understand how to interact with a Linux machine through the command-line interface (CLI).

I learned basic Linux commands, filesystem navigation, searching for information, and using shell operators to combine commands and redirect output.

Linux is widely used in web servers, cloud infrastructure, embedded systems, mobile devices, and cybersecurity environments. Understanding Linux is therefore an important foundation for anyone pursuing cybersecurity.

2. Tasks and What I Learned

Task 1 – Introduction

This task introduced Linux and its real-world applications.

I learned that Linux is an open-source, Unix-like operating system used in many different environments.

Some common applications include:

- Web servers and hosting infrastructure.
- Mobile devices and embedded systems.
- Industrial control systems.
- Point-of-sale systems.
- Cybersecurity tools and platforms.

What I learned:

Linux is not limited to desktop computers. It is an important operating system in modern technology, especially in server administration and cybersecurity.

Practical evidence:

"Task 1 Screenshot" (screenshots/task-1.png)

Task 2 – Talking to Linux

This task introduced me to the Linux terminal and basic commands.

I practiced the following commands:

1. "whoami"

Displays the username of the currently logged-in user.

whoami

2. "echo"

Displays text in the terminal.

echo "TryHackMe"

For multiple words, quotation marks help keep the text together as one argument.

What I learned:

The terminal allows users to interact directly with the operating system using commands. The "whoami" command is useful for identifying the current user and understanding which account is being used.

Practical evidence:

"Task 2 Screenshot" (screenshots/task-2.png)

Task 3 – Finding Your Way Around

This task introduced Linux filesystem navigation.

I practiced four important commands:

Command| Purpose
"ls"| Lists files and directories
"cd"| Changes the current directory
"cat"| Displays the contents of a file
"pwd"| Displays the current working directory

Practical examples:

ls

Lists the contents of the current directory.

cd folder_name

Moves into the specified directory.

cat filename

Displays the contents of a file.

pwd

Shows the absolute path of the current working directory.

What I learned:

I learned how to navigate the Linux filesystem without depending on a graphical interface. I also understood the difference between a file and a directory and how to read file contents using the terminal.

My lab observations:

- Number of folders: [Insert your observed result]
- Directory containing the file: [Insert your observed directory]
- File contents: [Insert the actual contents]

Practical evidence:

"Task 3 Screenshot" (screenshots/task-3.png)

Task 4 – Let the Machine Do the Searching

This task introduced commands used to search for files and specific text.

I learned two important commands:

1. "find"

Searches for files and directories by name or other specified criteria.

Example:

find -name "passwords.txt"

This searches for a file named "passwords.txt" within the current directory tree.

2. "grep"

Searches for matching text inside files.

Example:

grep "THM" access.log

This searches the "access.log" file for lines containing the text "THM".

During the practical exercise, I used "grep" to search a web server log file and locate a flag.

What I learned:

Searching through large files manually can be inefficient. Commands such as "find" and "grep" make it easier to locate files and extract relevant information.

These commands are particularly useful when analyzing logs during cybersecurity investigations.

Practical evidence:

"Task 4 Screenshot" (screenshots/task-4.png)

Task 5 – Shell Operators (Combining Commands)

This task introduced shell operators that control how commands execute and how their output is handled.

I learned four important operators:

Operator| Purpose
"&"| Runs a command in the background
"&&"| Runs the second command after the first finishes successfully
">"| Redirects output to a file, overwriting existing contents
">>"| Redirects output to a file by appending to existing contents

1. Background execution ("&")

sleep 30 &

Runs the command in the background, allowing the terminal to accept further commands.

2. Sequential execution ("&&")

mkdir test && cd test

Creates a directory and then changes into it if the first command succeeds.

3. Output redirection (">")

echo "TryHackMe" > thm

Creates a file named "thm" or replaces its existing contents with the new output.

4. Output appending (">>")

echo "Linux Fundamentals" >> thm

Adds new output to the end of the file without removing its previous contents.

To verify the file contents:

cat thm

What I learned:

Shell operators make command-line work more efficient. I learned how to execute commands in the background, control command execution, and save or append command output to files.

Understanding the difference between ">" and ">>" is especially important because using the wrong operator can overwrite existing information.

Practical evidence:

"Task 5 Screenshot" (screenshots/task-5.png)

---

3. Key Commands Reference

The following table summarizes the commands I practiced throughout this room.

Command| Description
"whoami"| Shows the current username
"echo"| Prints text
"ls"| Lists directory contents
"cd"| Changes directory
"cat"| Reads file contents
"pwd"| Shows the current working directory
"find"| Searches for files and directories
"grep"| Searches for matching text in files

4. Skills Gained

After completing this room, I gained practical experience in:

- Understanding the purpose and applications of Linux.
- Interacting with Linux through the terminal.
- Identifying the current user.
- Navigating directories and reading files.
- Searching for files and text within files.
- Analyzing basic log information.
- Combining commands using shell operators.
- Redirecting and appending command output.

5. Conclusion

Completing Linux Fundamentals Part 1 gave me a practical introduction to working with Linux through the command line.

I now understand how to execute basic commands, navigate the filesystem, search through files, and use shell operators.

These skills provide a foundation for more advanced Linux topics, including file permissions, user management, process management, system administration, and cybersecurity operations.

This is an important first step in developing the Linux knowledge required for my cybersecurity learning journey.

---

6. References

- "TryHackMe – Linux Fundamentals Part 1" (https://tryhackme.com/room/linuxfundamentalspart1)
- "Linux Manual Pages" (https://man7.org/linux/man-pages/)

Author: [Abdulaziz Usman]

Platform: TryHackMe
Repository: TryHackMe Linux Fundamentals Part 1
