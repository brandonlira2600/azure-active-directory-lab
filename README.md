# azure-active-directory-lab
Active Directory / Windows Server Home Lab

Overview
  This project simulates a small enterprise Windows environment hosted in Microsoft Azure. The lab was designed to provide hands-on experience with Active Directory administration, Group Policy, DNS, DHCP, authentication, and troubleshooting scenarios commonly encountered in IT support and systems administration roles.

Environment
  Infrastructure
  Microsoft Azure
  Windows Server (Domain Controller)
  Windows Client VM
  Azure Virtual Network
  Core Services
  Active Directory Domain Services (AD DS)
  DNS
  DHCP
  Group Policy
  Kerberos Authentication
  
Project Objectives
  The goal of this lab was to build and manage an enterprise-style Active Directory environment while practicing common administrative and troubleshooting tasks.

Implementation
  Active Directory Deployment
  Created Azure Resource Group and Virtual Network
  Deployed Windows Server virtual machine
  Installed Active Directory Domain Services
  Promoted server to Domain Controller
  Configured DNS for domain services
  Organizational Structure

Created Organizational Units (OUs) to simulate a business environment:
  Branches
  Users
  Groups
  Computers
  Client Management
  Joined a Windows client VM to the domain
  Verified domain authentication
  Tested user logon functionality
  Group Policy Administration

Created and applied Group Policy Objects (GPOs) to:
  Manage user settings
  Apply computer configurations
  Simulate organizational security policies
  DHCP Administration

Configured and managed:
  DHCP Server role
  Scope creation
  Scope options
  IP exclusions
  Lease durations
  DHCP reservations

Troubleshooting Scenarios
  To simulate real-world IT support responsibilities, multiple troubleshooting exercises were performed:

  DNS and Domain Controller Discovery
    Queried DNS host records
    Validated SRV records
    Located domain controllers through DNS
  Kerberos Authentication
    Requested Kerberos tickets as a standard domain user
    Inspected authentication tickets
    Verified successful domain authentication
  Secure Channel Verification
    Examined workstation secure channel status
    Verified system time synchronization
    Investigated domain trust-related issues
  DNS Failure Simulation
    Introduced a DNS misconfiguration on a domain member workstation
    Diagnosed connectivity and authentication failures
    Restored proper DNS settings
  Validated successful domain operations after remediation

  
Skills Demonstrated
  Active Directory Administration
  Azure Virtual Machines
  DNS Administration
  DHCP Administration
  Group Policy Management
  Active Directory Troubleshooting
  Windows Server Administration
  User and Computer Management
  Kerberos Authentication
  IT Support Methodology
  Enterprise Environment Simulation

Key Takeaways
This project provided practical experience building and managing a Windows domain environment from the ground up. Through implementation and troubleshooting exercises, I gained hands-on experience with the core technologies that support enterprise identity, authentication, networking, and endpoint management.
