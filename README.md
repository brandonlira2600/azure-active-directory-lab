# Active Directory / Windows Server Home Lab

## Overview
This project simulates a small enterprise Active Directory environment built in Microsoft Azure. The lab was designed to provide hands-on experience with Windows Server administration, Active Directory, DNS, DHCP, Group Policy, Kerberos authentication, and troubleshooting common domain-related issues.

## Technologies Used
* Microsoft Azure
* Windows Server
* Active Directory Domain Services
* DNS
* DHCP
* Group Policy
* Powershell
* Windows Client VM

## Initial Setup
* Created Virtual Network and VM
* Edit IP configuration to Static IP
* Adding Address Space for Virtual Network
* Deploying Bastion
* Add Roles and Features
* Promote server to Domain Controller

## Active Directory Administration
### Organizational Unit Strucutre
* Branches
* Groups
* Users
* Computers
Configured OUs to organize users, computers and groups from 2 branches, Boston and Chicago.

### User and Group Management
* Created user accounts
* Created security groups
* Organized accounts within appropriate OUs
* Copied users and moved to other branch

## Joining a Client PC to the Domain
### Tasks Performed
* Configured the client VM to use the Domain Controller as its DNS server
* Verified network connectivity between the client and Domain Controller
* Joined the client workstation to the domain
* Restarted the workstation to apply changes
* Verified successful domain authentication
### Validation
After joining the domain:
* Confirmed the computer account appeared in Active Directory Users and Computers
* Logged in using a domain user account
* Verified communication with the Domain Controller

## Group Policy Management
### Tasks Performed
* Created Group Policy Objects
* Linked GPOs to Organizational Units. Computer and User Configuration
* Applied user and computer policies
* Forced policy updates using gpupdate
* Verified policy application

## DHCP Configuration
### Tasks Performed
*  Created multiple DHCP scopes
* Configured exclusion ranges within each scope 
* Configured DHCP options including Default Gateway and DNS Server settings
* Modified and verified DHCP lease duration settings
* Created DHCP reservations for devices requiring consistent IP addresses
* Validated DHCP configuration server-side


