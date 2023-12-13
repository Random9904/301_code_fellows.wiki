### Why it matters
Control access and host resources for the network, the Microsoft way
\
One place Linux does *not* have a stranglehold

### What exactly is “Active Directory” and are the key services it provides?
[Microsoft’s](https://www.cyberark.com/what-is/active-directory/) directory and identity management service for Windows domain networks.
- Active Directory Domain Services (AD DS) – the core Active Directory service used to manage users and resources
- Active Directory Lightweight Directory Services (AD LDS) – a low-overhead version of AD DS for directory-enabled applications
- Active Directory Certificate Services (AD CS) – for issuing and managing digital security certificates
- Active Directory Federation Services (AD FS) – for sharing identity and access management information across organizations and enterprises
- Active Directory Rights Management Services (AD RMS) – for information rights management (controlling access permissions to documents, workbooks, presentations, etc.)

### What are the differences between a domain, forest, and tree in Active Directory?
- [Domain](https://www.cyberark.com/what-is/active-directory/) is a collection of objects (e.g. users, devices) that share the same Active Directory database. A domain is identified by a DNS name like company.com
- Tree is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com)
- Forest is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network

### How can objects (e.g. users, devices) within a domain be grouped?
Organizational units (OUs) 

### Explain the benefits of Active Directory, as you would to a family member.
Say you work in an office, active directory (AD) is the office itself. Before going into the office, the keycard is used by the AD to verify identity. Once inside, your boss which is part of the AD, tells you what's up. Becky from sales is getting fired today, so the guard from AD watches over her so she leaves quietly