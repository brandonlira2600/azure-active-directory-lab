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

## Kerberos Authentication
### Tasks Performed
* Deployed the Kerberos authentication lab environment using Azure Deploy a Custom Template
* Examined Ticket-Granting Tickets (TGTs) and Service Tickets
* Accessed resources using DNS hostnames to trigger Kerberos authentication
* Observed the relationship between the client workstation, Domain Controller, and service requests
* Verified ticket issuance using built-in Windows tools
### Key Concepts Demonstrated
* Difference between a Ticket-Granting Ticket (TGT) and a Service Ticket
* Importance of DNS name resolution in Kerberos authentication
* What successful ticket issuance proves about authentication
* Limitations of Kerberos tickets and what they do not validate
### Validation
* Verified TGT creation after domain logon
* Verified Service Ticket issuance when accessing network resources
* Confirmed successful Kerberos-based authentication using domain credentials


## Project Summary
This lab provided hands-on experience deploying and managing a Windows Server environment in Microsoft Azure. Throughout the project, I configured and administered Active Directory Domain Services, DNS, DHCP, Group Policy, domain-joined workstations, and Kerberos authentication.

### Key skills demonstrated include:

* Active Directory administration
* User and group management
* Organizational Unit design
* DNS and DHCP configuration
* Group Policy implementation
* Domain workstation deployment
* Kerberos authentication concepts
* Windows Server administration
* Azure virtual networking and infrastructure
* Troubleshooting domain services and authentication issues
### This project strengthened my understanding of enterprise identity, networking, authentication, and systems administration in a Windows-based environment.

