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

