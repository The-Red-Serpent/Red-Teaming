## Domain
An Active Directory Domain is a logical and administrative boundary within an Active Directory environment that contains and manages a collection of users, computers, groups, and other network resources. It uses a centralized database for authentication, authorization, and security management, allowing administrators to control access to resources through a common set of policies.
<br></br>
<p align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSGaG_aKV23dNIQPlJqwjNZhpvu9n8j_lfPA_WVFGlSe6iNBd2XU3rfxvie&s=10" alt="Architecture Diagram" width="600">
</p>
<br> </br>


## Tree
An Active Directory Tree is a hierarchical collection of one or more Active Directory domains that share a contiguous DNS namespace and are connected through automatic two-way transitive trust relationship.

```
# Tree Example
company.com
 ├── sales.company.com
 └── hr.company.com
```
<br></br>
![image](https://cdn.infrasos.com/wp-content/uploads/2023/10/Untitled-2-4.png)
<br></br>

##  Forest
A Forest is the highest-level logical structure in Active Directory that consists of one or more Active Directory trees. All trees within a forest share a common schema, configuration, and global catalog, and are connected through automatic two-way transitive trust relationships, enabling centralized management, authentication, and resource sharing across the entire environment.
<br></br>

<p align="center">
  <img src="https://ad4noobs.justin-p.me/terminology_installing_a_active_directory/domain_tree_forest/domain_tree_forest_05.png" alt="Architecture Diagram" width="600">
</p>
<br></br>

##  Organizational Units (OUs)
An Organizational Unit (OU) is a container in an Active Directory domain that organizes users, computers, and groups. It allows delegation of administrative control and serves as a scope for applying Group Policy settings. OUs can be nested to create a structured hierarchy.
<br></br>

<p align="center">
  <img src="https://cdn.hashnode.com/res/hashnode/image/upload/v1691363420865/8a7b429b-d600-4ea7-ad33-ee3b9e9c13f2.jpeg" alt="Architecture Diagram" width="600">
</p>
<br></br>

## Schema
 A Schema is a set of rules and definitions that tells Active Directory:
- What types of objects can be created.
- What information each object can store.
- What attributes each object can have.
- What rules must be followed when creating or modifying objects.

## Site
An Active Directory Site is a logical representation of a physical network location that consists of one or more well-connected IP subnets. Sites are used by Active Directory to optimize authentication, replication, and the location of domain services by reflecting the organization's network topology rather than its administrative structure.

- When a user logs in, the client determines which site it belongs to based on its IP address and contacts the nearest domain controller instead of one across the WAN.

With sites:

- Clients authenticate to the nearest domain controller.
- Replication is optimized.
- WAN bandwidth is conserved.
- Services such as Global Catalog are located efficiently.

An Active Directory Domain can span multiple physical locations, but the Domain Controllers (DCs) in those locations must have network connectivity so they can replicate Active Directory data.

```
                                                         Contoso.com Domain
                                                               |
                                               -----------------------------------
                                               |                                 |
                                           Headquarters                     Branch Office
                                             Site A                            Site B
                                            DC1                              DC2
                                          192.168.1.0/24                  10.10.10.0/24
                                               |                                 |
                                               +----------- WAN/VPN/MPLS --------+
```
Here:
- DC1 and DC2 belong to the same domain (contoso.com).
- They are in different AD Sites because they're in different physical locations.
- The WAN/VPN/MPLS link provides the physical network connectivity.
- The Site Link in Active Directory tells the DCs when and how to replicate.

## Subnet
An Active Directory Subnet is an IP address range that is mapped to an Active Directory Site, enabling clients to identify their site and locate the nearest Domain Controller for authentication and other directory services.

Suppose you have two offices:
```
Mumbai Office
Site: Mumbai
Subnet: 192.168.1.0/24

Delhi Office
Site: Delhi
Subnet: 10.10.10.0/24
```
A user in Delhi gets this IP address:
```
10.10.10.55
```
The client checks:
```
10.10.10.55
        │
        ▼
Matches subnet
10.10.10.0/24
        │
        ▼
Belongs to Delhi Site
        │
        ▼
Contact DC in Delhi

```
Without the subnet mapping, Active Directory wouldn't know which site the client belongs to.


<p align="center">
  <img src="https://www.techtutsonline.com/wp-content/uploads/2015/08/Active-Directory-Sites.jpg" alt="Architecture Diagram" width="600">
</p>



## Realm 
A realm is a Kerberos authentication boundary that defines where user and service credentials are stored and validated. Each Active Directory domain functions as a Kerberos realm, and realms are primarily used when Active Directory interoperates with non-Windows Kerberos systems.

```
Active Directory domain: example.com
Corresponding Kerberos realm: EXAMPLE.COM
```
<br> </br>

## Distinguished Name
A Distinguished Name (DN) is the unique full path that identifies an object (like a user, group, or computer) in Active Directory. It specifies the exact location of the object within the AD hierarchy, including its OU, domain, and any parent containers.
```
CN=John Doe,OU=HR,DC=example,DC=com
```
<br></br>

## Fully Qualified Domain Name
A Fully Qualified Domain Name (FQDN) is the complete, exact domain name of a computer, server, or network resource in the DNS hierarchy. It specifies its exact location in the domain name system, including the host name and all domain levels up to the top-level domain (TLD).

```
hostname.subdomain.domain.tld
```

Example: 
`server01.hr.example.com`
- `server01` → host/computer name
- `hr` → subdomain or OU-level grouping
- `example` → second-level domain
- `com` → top-level domain
<br></br>

## Container
A container in Active Directory is an object that can hold (contain) other Active Directory objects. Those child objects can include users, computers, groups, other containers, or Organizational Units (OUs). The easiest way to understand containers is to think of Active Directory as a hierarchical tree.

```
DC=contoso,DC=com
│
├── CN=Users
│    ├── Alice
│    ├── Bob
│    └── HR Group
│
├── OU=IT
│    ├── John
│    ├── PC-01
│    └── OU=Servers
│
└── CN=Computers
     ├── PC-02
     └── PC-03

```
<br></br>

## Domain Controller (DC)

A Domain Controller is a server that runs Active Directory Domain Services (AD DS). It is responsible for authenticating users and computers, authorizing access to resources, storing Active Directory data, and replicating directory information within a domain. A DC acts as the central authority for identity and access management in an Active Directory environment.
<br></br>


## Global Catalog Server
A Global Catalog (GC) Server is a domain controller in an Active Directory forest that stores a full, writable copy of all objects in its own domain and a partial, read-only copy of objects from every other domain in the forest. It enables users and applications to quickly locate Active Directory objects and supports forest-wide authentication and directory searches.

Key Functions of a Global Catalog Server:
- Stores a complete copy of all objects in its own domain.
- Stores a partial replica (selected attributes) of objects from all other domains in the forest.
- Enables forest-wide searches for users, groups, computers, and other AD objects.
- Assists with user logon by providing Universal Group Membership information.
- Helps applications such as Microsoft Exchange locate recipients across the forest.

Why it exists: Without GC, cross-domain queries would require contacting every domain. GC enables forest-wide searches from a single server.
<br></br>

<p align="center">
  <img src="https://networkencyclopedia.com/wp-content/uploads/2019/08/global-catalog-active-directory-infrastructure.jpg" alt="Architecture Diagram" width="600">
</p>
<br></br>


## Group Policy Object

A Group Policy Object (GPO) is a set of rules that administrators apply to user and computer accounts in an Active Directory environment. These rules control system behavior, security settings, and user experience, ensuring consistency across all devices. In other words, the GPO prevents users from going rogue, delivering centralized governance across devices and users at scale. GPO are stored in the DC in \\<domain.dns>\SYSVOL\<domain.dns>\Policies\<GPOName>\, inside two folders User and Machine. If you have the right to edit the GPO you can connect to the DC and replace the files. Planned Tasks are located at Machine\Preferences\ScheduledTasks.

A GPO can be linked to:
```
Site
Domain
Organizational Unit (OU)
```

Users and computers inherit the GPOs linked to the container they belong to.

There are two primary Group Policy Object types:

- **Local Group Policy**  applies only to a single machine and is managed independently.
- **Domain-Based GPO** is managed through Active Directory and applies settings to groups of users or devices across the network.

GPOs are structured into two scopes:

- **User Configuration**: Controls the user environment – desktop settings, application access, folder redirection, and more.
- **Computer Configuration**: Applies system-wide settings like firewall rules, password policies, and software controls.

Every Group Policy Object is made up of:

- **Group Policy Template (GPT)**: Stored in the SYSVOL folder of domain controllers; contains policy files, scripts, and templates.
- **Group Policy Container (GPC)**: Stored in Active Directory; holds metadata such as version, status, and permissions.

### Structure of a GPT folder

A typical GPO folder looks like this:
```
{GUID}
│
├── GPT.INI
├── Machine
│   ├── Registry.pol
│   ├── Scripts
│   └── Preferences
│
└── User
    ├── Registry.pol
    ├── Scripts
    └── Preferences
```
Important files include:

- GPT.INI – version information for the GPO
- Machine – computer configuration settings
- User – user configuration settings
- Registry.pol – registry-based policy settings
- Scripts – startup, shutdown, logon, and logoff scripts
- Preferences – Group Policy Preferences data.
<br> </br>


## Security Identifier (SID)
A Security Identifier (SID) is a unique value used in Windows operating systems to identify user accounts, groups, and other security principals. SIDs are essential in Windows security because they are used to control access to resources—permissions are assigned to SIDs, not to the human-readable names of accounts.

```
S-1-5-21-DomainIdentifier-RID
```

- **S** → Indicates it is a Security Identifier (SID)
- **1** → Revision level
- **5** → Identifier authority (NT Authority)
- **21-DomainIdentifier** → Unique identifier for the domain or computer
- **RID** → Relative Identifier, identifying the specific user, group, or computer within that domain
<br> </br>

## Relative Identifier

A RID is the last part of a Security Identifier (SID) in Windows, used to uniquely identify a user, group, or computer within a domain.Each object in a domain shares the same domain SID prefix, and the RID differentiates them.

| RID   | Who it belongs to     |
| ----- | --------------------- |
| 500   | Administrator account |
| 501   | Guest account         |
| 512   | Domain Admins group   |
| 1000+ | Normal user accounts  |
<br></br>


## Global Unique Identifier (GUID)

<p align="justify">Global Unique Identifier is a unique 128-bit value assigned when a domain user or group is created. This GUID value is unique across the enterprise, similar to a MAC address. Every single object created by Active Directory is assigned a GUID, not only user and group objects. The GUID is stored in the `ObjectGUID` attribute</p>
<br></br>

## Foreign Security Principals
A foreign security principal (FSP) is an object created in AD to represent a security principal that belongs to a trusted external forest. They are created when an object such as a user, group, or computer from an external (outside of the current) forest is added to a group in the current domain. They are created automatically after adding a security principal to a group. Every foreign security principal is a placeholder object that holds the SID of the foreign object (an object that belongs to another forest.) Windows uses this SID to resolve the object's name via the trust relationship. FSPs are created in a specific container named ForeignSecurityPrincipals with a distinguished name like cn=ForeignSecurityPrincipals,dc=inlanefreight,dc=local.

## Access Control List
An Access Control List (ACL) in Active Directory (AD) is an ordered collection of rules that determines which users, groups, or service accounts (known as security principals) can access or modify a specific directory object (such as a user account, group, Organizational Unit [OU], or computer object) and what actions they are allowed to perform.

Two Main Types of ACLs:
- Discretionary Access Control List (DACL): Defines who is allowed or denied access to the object and what specific rights they have.
- System Access Control List (SACL): Used by administrators to log and audit successful or failed attempts to access an object into the Windows Security Event Log.

## Access Control Entry
An ACL is made up of one or more Access Control Entries (ACEs). Each ACE is an individual rule inside the ACL.

A standard ACE contains:
- Trustee (Security Principal): The specific user, security group, or computer account the ACE applies to.
-  Access Type: Whether the ACE Allows, Denies, or Audits the permission.
-  Permissions / Rights: What actions are permitted or blocked. These can be:
	• Standard Permissions: Read, Write, Delete, Change Owner.
	• Extended/Property-Specific Rights: AD-specific actions like Reset Password, Receive As, Send As, or modifying specific object attribute

<p align="center">
  <img src="https://www.researchgate.net/profile/Simon-Parkinson-2/publication/257537216/figure/fig1/AS:614254235381766@1523461030163/Access-Control-List-illustration.png" alt="Architecture Diagram" width="600">
</p>


## Security Descriptor
A Security Descriptor in Active Directory (AD) is a data structure attached to every directory object (such as a user, group, computer, or Organizational Unit) that defines who owns it, who can access or modify it, and how actions on it are audited.

A security descriptor stored on an Active Directory object contains the following main elements:
- Owner SID: A unique Security Identifier (SID) identifying the user or group that owns the object. The owner can change the object's permissions.
- Primary Group SID: A SID used primarily for POSIX and legacy compatibility.
- Discretionary Access Control List (DACL): The list that defines which users or groups are allowed or denied specific permissions (like read, write, or delete) on the object.
- System Access Control List (SACL): The list that controls which access attempts or actions generate audit logs for security tracking and incident response.
- Control Bits (Control Flags): A set of flags that qualify the meaning of the descriptor, handle inheritance rules, and manage how permissions flow down to child objects

## AdminCount
The `adminCount` attribute is like a “VIP badge” on certain accounts. If a user has `adminCount = 1`, it means they are or were a privileged account, such as a Domain Admin, and their permissions are protected to prevent tampering. AD uses a background process called AdminSDHolder to enforce this protection, making sure these high-value accounts maintain their special access rights.

<br></br>


## MachineAccountQuota
Machine Account Quota (MAQ), or `ms-DS-MachineAccountQuota`, is an Active Directory (AD) setting that determines the maximum number of computer accounts an individual non-administrative user is allowed to create in the domain.
<br></br>

## Group Managed Service Account
A Group Managed Service Account (gMSA) is a specialized, non-interactive Active Directory domain account (msDS-GroupManagedServiceAccount) designed to provide automatic password management and simplified Service Principal Name (SPN) management for Windows services, scheduled tasks, and application pools running across one or multiple servers. Only computer accounts or security groups explicitly listed in the account's PrincipalsAllowedToRetrieveManagedPassword attribute can query a domain controller over secure RPC to retrieve the current and previous password blobs.

Example:
```
COMPANY\gmsa_web$
```

The $ symbol at the end identifies it as a managed service account.

Traditionally, services run using normal domain service accounts.

For example:

    Username: DOMAIN\svc_sql

    Password: MyPassword123

This creates security and maintenance problems:

- Passwords need periodic rotation.
- Administrators must manually update passwords.
- Passwords may be stored in scrpts or configuration files.
- The same password might be reused across multiple servers.

GMSA solves these problems by automatically managing passwords through Active Directory.

## KDS
KDS stands for Key Distribution Service.It is a Windows Server service responsible for supporting the generation and management of GMSA passwords.

Functions of KDS:

- Helps generate managed passwords.
- Uses the KDS Root Key as cryptographic secret material.
- Supports consistent password generation across domain controllers.
- Supports automatic password rotation.

## KDS Root Key

The Key Distribution Service (KDS) Root Key is a cryptographic key in Active Directory (AD) that facilitates the secure generation and distribution of passwords for Group Managed Service Accounts (gMSA). It is stored within AD and ensures that only authorized Domain Controllers (DCs) can generate and manage gMSA passwords. 

How does KDS Root Key work?

- Administrator creates a KDS Root Key.
- The key is stored in Active Directory.
- Domain controllers receive the key through AD replication.
- KDS uses the Root Key and other inputs to generate GMSA passwords.
- Authorized computers can retrieve the managed password information from domain controllers.

## Important Components
| Component | Purpose |
| --- | --- |
| GMSA | Managed service account used to run applications and services. |
| KDS | Key Distribution Service used for generating managed passwords. |
| KDS Root Key | Cryptographic key used by domain controllers to generate managed passwords. |
| Domain Controller | Provides managed password information to authorized computers. |
| Authorized Principals | Computers or groups permitted to retrieve the managed password. |

## Important Attributes
| Attribute | Purpose |
| --- | --- |
| `msDS-ManagedPassword` | Contains the managed password data for the gMSA, including the current password and related password information. |
| `msDS-ManagedPasswordId` | Identifies the current managed password version. |
| `msDS-ManagedPasswordInterval` | Specifies the password rotation interval, in days. |
| `msDS-GroupMSAMembership` | Contains the security descriptor that determines which computers or groups are authorized to retrieve the managed password. |
| `msDS-ManagedPasswordPreviousId` | Not a standard documented gMSA attribute. Do not confuse it with `msDS-ManagedPasswordId`. |


## LAPS
LAPS (Local Administrator Password Solution, now natively known as Windows LAPS) is a Microsoft security feature that automatically generates, rotates, and stores unique local administrator passwords for domain-joined devices in Active Directory or Microsoft Entra ID. Instead of sharing one static local admin password across many machines, each device gets its own randomized password that only authorized administrators can view. It is Implememted to make sure that  If one machine is compromised, attackers cannot reuse its local admin password on other devices via pass-the-hash or credential replay attacks

## LAPS Abuse
The main attack scenario is excessive permissions on LAPS password attributes.

For example:

- An ordinary domain user has permission to read LAPS passwords.
- That user retrieves the local administrator password of PC01.
- The user can potentially authenticate as the local administrator on PC01.

| Attribute | Purpose |
| --- | --- |
| `ms-Mcs-AdmPwd` | Stores legacy LAPS password |
| `ms-Mcs-AdmPwdExpirationTime` | Password expiration timestamp |
| `msLAPS-Password` | Stores Windows LAPS password |
| `msLAPS-EncryptedPassword` | Stores encrypted Windows LAPS password |
| `msLAPS-PasswordExpirationTime` | Password expiration timestamp |
| `msLAPS-EncryptedPasswordHistory` | Stores encrypted password history, when configured |
## Tombstone
Tombstone is a container object in AD that holds deleted AD objects. When an object is deleted and the Recycle Bin is not enabled, the object enters the **Tombstone state** as a part of Active Directory’s internal process for marking deleted objects. When an object is deleted from AD, the object remains for a set period of time known as the `Tombstone Lifetime,` and the `isDeleted` attribute is set to `TRUE`. Once an object exceeds the `Tombstone Lifetime`, it will be entirely removed.

- A **deleted object placeholder** in AD.
- Objects remain in **tombstoned** state for a **defined lifetime** before full deletion.
- Attribute `isDeleted = TRUE`.
<br></br>


## Active Directory Recycle Bin

<p align="justify">It is a feature that allows for the recovery of deleted AD objects, such as users, groups, and organizational units, without requiring a system restore. When an object is deleted, it enters a "soft delete" state where its data is preserved, and it can be restored with all its attributes, including group memberships and passwords</p>
 
- Allows recovery of deleted AD objects with **attributes and group memberships preserved**.
- Must be **enabled manually**.
- Default retention: **180 days**.
<br></br>

## SYSVOL
The SYSVOL folder is a shared directory on each domain controller in an Active Directory environment. It contains critical data such as Group Policy Objects (GPOs), Logon scripts, and other AD-related files that need to be replicated between domain controllers within the same domain. SYSVOL ensures that domain controllers maintain a consistent copy of data for the proper functioning of the network.
<br></br>

## NTDS.DIT 
It is a critical database file in Active Directory, stored on every Domain Controller in the `C:\Windows\NTDS\` directory. An attacker who copies it, together with the SYSTEM registry hive needed to decrypt it, walks away with the credentials of the entire organisation, including Domain Admins and KRBTGT. It contains all the essential information about the Active Directory environment, including:
- Directory Objects: User accounts, groups, group memberships, and computer accounts.
- Credentials: Password hashes for all domain users, service accounts, and administrative objects.
- Configuration Data: Group policy settings, domain trusts, and schema definitions
<br></br>

## Services

AD is a Directory Service(A directory service is like a digital phone book or catalog for a network, where information about users, computers, devices, and other resources is stored and organized.)

#### Key features provided by AD:

| **Service Provided**                         | **Description**                                                             | **Component Involved**    |
| -------------------------------------------- | --------------------------------------------------------------------------- | ------------------------- |
| **User and Computer Authentication**         | Verifies login credentials of users and computers.                          | AD DS                     |
| **Assigning Permissions and Access Control** | Controls who can access which resources (files, printers, etc.).            | **AD DS**                 |
| **Organizing and Storing Resource Info**     | Stores and organizes user accounts, computers, groups, and other resources. | **AD DS**                 |
| **Applying Group Policies**                  | Enforces settings like password requirements, software installation, etc.   | **Group Policy in AD DS** |
| **Centralized Management**                   | Allows centralized control of users, devices, and network resources.        | **AD DS**                 |
| **Time Synchronization**                     | Ensures all computers in the network have synchronized time.                | **AD DS**                 |





