# Enterprise Active Directory Deployment and Identity Management

## Project Overview

As part of my continuous professional development in cybersecurity and IT infrastructure, I decided to build an Active Directory lab that simulates a typical enterprise IT environment.

Having previously worked with IT infrastructure and network administration, I wanted to explore Active Directory from a security engineering perspective, with particular attention to identity management, access control and the principle of least privilege.

The idea behind this project is not just to deploy a domain controller, but to understand how organisations can securely manage users, computers and access to shared resources from a centralised environment.

This project also serves as the foundation for my upcoming labs on Active Directory hardening, privileged access management, security monitoring and threat detection.

## Project Objectives

The main objectives of this project are to:

- Build an isolated enterprise network using VMware Workstation.
- Deploy and configure Active Directory Domain Services and DNS.
- Design an organisational unit structure that reflects a typical business environment.
- Implement centralised user and computer management.
- Configure role-based access control using the AGDLP model.
- Manage access to departmental resources using security groups.
- Delegate administrative responsibilities without granting unnecessary privileges.
- Test and validate the implemented security controls.

## Technologies Used

| Technology | Purpose |
|---|---|
| VMware Workstation | Virtual infrastructure |
| Windows Server 2025 | Domain controller and server services |
| Windows 11 | Domain-joined workstations |
| Active Directory Domain Services | Centralised identity management |
| DNS | Domain name resolution |
| PowerShell | Administration and configuration validation |
| SMB | Network file sharing |
| NTFS | File and folder access control |

## Lab Environment

I designed the lab to operate within an isolated virtual network. This allows me to experiment with different configurations and security controls without affecting external or production systems.

| Configuration | Value |
|---|---|
| Network address | `192.168.5.0/24` |
| Subnet mask | `255.255.255.0` |
| Domain controller IP | `192.168.5.5` |
| Preferred DNS server | `192.168.5.5` |
| Domain name | `faradlab.net` |
| NetBIOS name | `FARADLAB` |
| Network type | Host-only |

## Network Architecture

The lab is designed around a central domain controller responsible for authentication, DNS resolution and directory services. Domain-joined workstations and a file server provide an environment for testing user authentication, resource access and administrative policies.
![Architecture](/architecture.png)
## Implementation

### 1. Virtual Network Configuration

The first stage of the project involves setting up an isolated virtual network in VMware Workstation.

I selected a host-only network to separate the lab environment from external networks while allowing communication between the virtual machines.

The domain controller uses a static IP address to ensure that Active Directory and DNS services remain consistently accessible to domain members.

### 2. Active Directory Deployment

The next stage involves installing the Active Directory Domain Services role on Windows Server 2025 and promoting the server to a domain controller.

The root domain for this environment is `faradlab.net`, with `FARADLAB` as the NetBIOS name.

DNS is integrated with Active Directory to support domain name resolution, authentication and the discovery of directory services.

### 3. Organisational Unit Design

To make the environment more representative of a real organisation, I designed an organisational unit structure covering four departments:

- Human Resources
- Finance
- Information Technology
- Management

Separate organisational units are also used for workstations, servers, security groups, administrative accounts, service accounts and disabled accounts.

This structure makes it easier to manage directory objects, apply Group Policies and delegate administrative responsibilities as the environment grows.

### 4. User and Security Group Management

Rather than assigning permissions individually to users, I adopted a group-based approach to access management.

Users are organised according to their departments and assigned to the appropriate security groups.

The aim is to simplify access management while ensuring that users only have access to the resources required to perform their duties.

### 5. Role-Based Access Control Using AGDLP

One of the main security objectives of this project is to implement role-based access control using the AGDLP model.

AGDLP stands for:

- Accounts
- Global Groups
- Domain Local Groups
- Permissions

The model works by placing user accounts into global security groups, adding those groups to domain local groups and assigning resource permissions to the domain local groups.

For example:

```text
HR User Accounts
       |
       v
HR_Users_SG
       |
       v
DL_HR_Modify
       |
       v
HR Shared Folder
```

This approach makes it easier to manage permissions when employees join, leave or move between departments.

### 6. Domain Integration

Windows workstations are joined to the `faradlab.net` domain to allow users to authenticate using their domain accounts.

The computer objects are then organised into their respective organisational units, providing a foundation for centralised endpoint management and future Group Policy configurations.

### 7. Departmental File Sharing

Departmental shared folders are designed to demonstrate how security groups, share permissions and NTFS permissions can be used together to control access to organisational resources.

For example, an HR employee should be able to access the HR shared folder but should not automatically have access to confidential Finance documents.

This demonstrates the practical application of least privilege and role-based access control.

### 8. Administrative Delegation

In an enterprise environment, not every IT administrator requires full administrative access to Active Directory.

To demonstrate this, the lab includes a helpdesk security group with limited administrative responsibilities, such as resetting passwords for users within a designated organisational unit.

The objective is to allow helpdesk personnel to carry out routine support activities without granting them Domain Admin privileges.

## Security Controls

The main security controls addressed in this project are:

| Security control | Purpose |
|---|---|
| Network isolation | Separates the lab from external networks |
| Centralised authentication | Provides consistent identity management |
| Role-based access control | Restricts access according to job responsibilities |
| Least privilege | Reduces unnecessary user permissions |
| Security group management | Simplifies resource access and permission auditing |
| Administrative delegation | Limits excessive administrative privileges |
| Account separation | Separates administrative and everyday user activities |
| NTFS permissions | Protects departmental files and folders |

## Testing and Validation

An important aspect of this project is ensuring that the configured security controls work as intended.

The following tests form part of the validation process.

| Test | Expected result | Actual result |
|---|---|---|
| Active Directory installation | Domain controller operational | Pending validation |
| DNS resolution | Domain resolves correctly | Pending validation |
| Workstation domain join | Successful | Pending validation |
| Domain user authentication | Successful | Pending validation |
| HR user accessing HR folder | Access granted | Pending validation |
| HR user accessing Finance folder | Access denied | Pending validation |
| Standard user performing administrative tasks | Restricted | Pending validation |
| Delegated helpdesk password reset | Successful within authorised OU | Pending validation |
| Helpdesk accessing unauthorised administrative functions | Access denied | Pending validation |

Actual results and supporting evidence will be added as each test is completed.

## Project Documentation and Screenshots

The project documentation covers the following implementation stages:

1. VMware virtual network configuration.
![Vmware-network](SCREENSHOTS/01-vmware-host-only-network.png)
2. Static IP address configuration.
![static_ip_config](SCREENSHOTS/02-dc01-static-ipv4.png)
3. Windows Server configuration.
![server_dash_board](SCREENSHOTS/03-server-manager-dashboard.png)
4. Active Directory Domain Services installation.
![adds_role_selection](SCREENSHOTS/04-ad-ds-role-selection.png)
5. Domain controller promotion.
![forest_config](SCREENSHOTS/05-new-forest-configuration.png)
6. Organisational unit structure.
![OU_structure](SCREENSHOTS/06-organisational-unit-structure.png)
7. User and security group management.
![Department_creation](SCREENSHOTS/07-departmental-user-creation.png)
8. Workstation domain integration.
![workstation_domain](SCREENSHOTS/08-client-domain-join.png)
9. File sharing and access permissions.
![file_share](SCREENSHOTS/09-hr-share-permissions.png)
10. Administrative delegation.
![rbac](SCREENSHOTS/10-helpdesk-delegation.png)

## Skills Developed

Through this project, I aim to strengthen my practical skills in:

- Active Directory administration
- Identity and Access Management (IAM)
- Windows Server administration
- Network infrastructure management
- Role-Based Access Control (RBAC)
- Privileged Access Management (PAM)
- PowerShell administration
- Security configuration and validation
- Technical documentation

## Key Takeaways

One of the key principles behind this project is that deploying Active Directory is only the beginning. Securing the environment, managing privileges and continuously monitoring user activities are equally important.

A poorly configured Active Directory environment can expose an organisation to unauthorised access, privilege escalation, credential compromise and lateral movement.

By incorporating security principles into the initial infrastructure design, I aim to build an environment that is easier to manage, monitor and secure.

## Future Improvements

This project is the first stage of a broader Active Directory security lab. I intend to extend the environment through the following projects:

| Lab | Project |
|---|---|
| Lab 1 | Enterprise Active Directory Deployment |
| Lab 2 | Active Directory Security Hardening Using Group Policy |
| Lab 3 | Role-Based Access Control and Least Privilege |
| Lab 4 | Windows LAPS Implementation |
| Lab 5 | Kerberos and NTLM Security Monitoring |
| Lab 6 | Privileged Access Management |
| Lab 7 | Active Directory Certificate Services Security |
| Lab 8 | Active Directory Integration with Wazuh SIEM |
| Lab 9 | Sysmon and Detection Engineering |
| Lab 10 | Active Directory Incident Response |
| Lab 11 | PowerShell Security Auditing and Automation |
| Lab 12 | Hybrid Identity Security Using Microsoft Entra ID |

## References

- [Microsoft Active Directory Domain Services Documentation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- [Microsoft Windows Server Documentation](https://learn.microsoft.com/en-us/windows-server/)
- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Wazuh Documentation](https://documentation.wazuh.com/current/)

## Disclaimer

This project is intended for educational purposes and professional development. All configurations and security testing are performed within an authorised, isolated virtual lab environment.

## Author

**Olanrewaju Adetoro**

MSc Cybersecurity | IT Infrastructure | Security Engineering | Cloud Security

This project is part of my continuous learning journey towards developing expertise in cybersecurity, identity security and security engineering.
