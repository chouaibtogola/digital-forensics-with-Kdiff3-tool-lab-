# digital-forensics-with-Kdiff3-tool-lab-

# Overview

This lab demonstrates the use of KDiff3, a 3-way diff and merge tool, to compare and analyze differences across three versions of a Linux SSH configuration file. The scenario simulates a real-world incident response investigation, where configuration drift may result from an administrator change, a baseline system state, and a potentially malicious modification.

The goal is to identify differences, evaluate changes across all three files, and produce a safe, unified configuration.

## Files Used

This lab uses three versions of the same configuration file:

sshd_config_base.txt → Original baseline configuration
sshd_config_admin.txt → Legitimate administrative modifications
sshd_config_attacker.txt → Suspicious or unauthorized modifications

## Tools Used

KDiff3 (3-way merge tool)
Linux environment (SIFT Workstation / Ubuntu)
Terminal (CLI execution)
SSH configuration sample files


# Walkthrough
it is pretty starightforward . the command is : kdiff3 file1 file1 file3
<img width="1350" height="759" alt="image" src="https://github.com/user-attachments/assets/c73c29c3-f677-4be0-8f2e-9ee41c7008ff" />

Then it opened a window highlighting the differences . within : PermitRootlogin ,maxauthtires and finally loglevel
<img width="1350" height="759" alt="image" src="https://github.com/user-attachments/assets/029b4130-fd82-4a81-841b-20edd6d00ca9" />

Now a second functionality mentioned in the official documentation was the merge function, which takes 3 files , and if for exemple within the 2 first files there is date : 5/19/2026 and in the third file the date : 6/19/2026 then it merges by picking only the change .
 But if all three objects are distinct then , it will just say : merge conflict

and so the command for that is kdiff3 file1 file2 file3  and also it will always consider file1 as the base . and the doc there is also a way to just put the merge result in an output file like : kdiff3 file1 file2 file3 -o outputfile
<img width="1350" height="759" alt="image" src="https://github.com/user-attachments/assets/3820f5b7-660f-4eea-967b-3f1b4446b604" />

And then we get a window that shows number of conflicts , solved conflicts and gives a clear display on the tampering and finally merges it above the 3 files
<img width="1350" height="759" alt="image" src="https://github.com/user-attachments/assets/84df375a-42a2-48b4-8f6c-df73d57d856b" />



