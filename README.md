# Basic-Penetration-Testing1-VULNHUB-MACHINE
Write-up for VulnHub Basic Pentesting 1 machin

## Introduction

Basic Pentesting 1 is a beginner-friendly vulnerable machine designed to teach the fundamental phases of a penetration test. The machine provides an opportunity to practice reconnaissance, scanning, exploitation, and basic post-exploitation activities in a safe laboratory environment.

The objective is not only to gain access to the target system but also to understand the methodology followed by security professionals when assessing the security of a system.

## Reconnaissance

Reconnaissance is the first phase of penetration testing. The goal is to identify systems available on the network and gather information about them.

In this lab, tools such as `arp-scan` can be used to discover active hosts on the local network.

Example:

```bash
sudo arp-scan -l
```

This process helps identify the IP address of the target machine. Without knowing the target's location on the network, further testing cannot be performed.

### Importance of Reconnaissance

* Identifies active devices.
* Maps the network environment.
* Reduces unnecessary scanning.
* Provides a starting point for further analysis.

## Scanning and Enumeration

After identifying the target, the next step is scanning. Scanning is used to determine which ports are open and which services are running.

A common tool for this task is Nmap.

Example:

```bash
nmap -sV <target_ip>
```

Nmap provides information about:

* Open ports
* Running services
* Service versions
* Potential attack surfaces

### Why Scanning is Important

Every network service represents a possible entry point. Understanding what services are available helps the tester identify potential vulnerabilities and determine suitable attack paths.

## Metasploit Framework (MSFConsole)

Metasploit Framework is a penetration testing platform used to develop, test, and execute exploits.

The primary interface is:

```bash
msfconsole
```

Metasploit simplifies the exploitation process by providing:

* Exploit modules
* Payloads
* Auxiliary modules
* Post-exploitation tools

### Benefits of Metasploit

* Standardized testing environment.
* Large collection of exploits.
* Easy payload generation.
* Session management capabilities.

## Exploits

An exploit is a piece of code that takes advantage of a vulnerability in a system or application.

When a vulnerability is discovered through enumeration, an appropriate exploit module can be selected.

The exploit attempts to trigger the vulnerability and gain control over the target system.

### Exploit Workflow

1. Identify vulnerability.
2. Select exploit module.
3. Configure target settings.
4. Execute exploit.
5. Obtain access if successful.

## Payloads

A payload is the code that runs on the target after successful exploitation.

The exploit opens the door, while the payload performs the desired action.

Common payload actions include:

* Opening a command shell.
* Creating a remote session.
* Gathering information from the system.

### Payload Configuration

A payload generally requires:

* Target IP address.
* Listener configuration.
* Communication settings.

Proper payload configuration is critical for successful access.

## Target System Access

If exploitation succeeds, a session is established with the target system.

The tester can then execute commands such as:

```bash
whoami
ls
ls -a
```

These commands help verify:

* Current user privileges.
* Available files and directories.
* Hidden files and configurations.

### Purpose of Initial Access Verification

The goal is to confirm that:

* The session is active.
* Commands can be executed.
* The target system has been successfully accessed.

## Post-Exploitation

After gaining access, the tester gathers additional information about the system.

Typical activities include:

* User enumeration.
* File discovery.
* Privilege assessment.
* Security configuration review.

Post-exploitation helps determine the impact of a successful attack and the level of access obtained.

## Learning Outcomes

The Basic Pentesting 1 machine helps students understand:

* Network reconnaissance techniques.
* Host discovery methods.
* Service scanning and enumeration.
* Metasploit Framework fundamentals.
* Exploit and payload concepts.
* Remote system access.
* Basic post-exploitation procedures.


