# Project 2: Windows Server 2025 Active Directory Infrastructure

**Focus:** Domain deployment, DNS, identity administration, and workstation domain join  
**Environment:** Oracle VirtualBox, Windows Server 2025 Standard Evaluation (Desktop Experience), Windows 11

## Objective

Deploy a small Active Directory Domain Services (AD DS) environment and join a Windows 11 workstation to demonstrate centralized identity and authentication.

## Lab architecture

| System | Role | Configuration |
|---|---|---|
| `DC01` | Domain controller and DNS server | `corp.local`, static host-only IP `192.168.56.10` |
| `KBEHNAM` | Domain-joined Windows 11 workstation | Host-only IP `192.168.56.108` at verification |
| VirtualBox | Hypervisor and virtual networking | NAT for internet, host-only for lab communication |

The domain was named `corp.local` and the NetBIOS domain name was `CORP`.

## Work performed

1. Created a Windows Server 2025 virtual machine using the **Standard Evaluation (Desktop Experience)** edition.
2. Renamed the server `DC01` and configured its host-only adapter with a static IPv4 address (`192.168.56.10/24`) and no host-only default gateway.
3. Installed **Active Directory Domain Services** and **DNS Server** through Server Manager.
4. Promoted DC01 to a domain controller by creating a new forest with root domain `corp.local`.
5. Created lab accounts including `Karim`, `HelpDesk`, and `ITAdmin`.
6. Configured the Windows 11 workstation to use DC01 for domain DNS and joined the workstation to `corp.local`.
7. Signed in with the domain account `CORP\Karim` and verified identity and domain trust.

## Verification

On the domain-joined workstation:

```cmd
whoami
```

Expected observed identity:

```text
corp\karim
```

The domain membership was visible in System Properties as `kbehnam.corp.local` / `corp.local`.

Connectivity and trust were tested with:

```powershell
Test-NetConnection 192.168.56.10 -Port 53
Test-NetConnection 192.168.56.10 -Port 389
Test-ComputerSecureChannel -Verbose
```

The TCP connectivity checks succeeded, and the secure-channel test returned `True` with a healthy trust message.

## Evidence

| File | Evidence |
|---|---|
| [01-windows-server-2025.png](Screenshots/01-windows-server-2025.png) | DC01 Server Manager / operating system and domain |
| [02-active-directory-domain.png](Screenshots/02-active-directory-domain.png) | `corp.local` in Active Directory Users and Computers |
| [03-domain-users.png](Screenshots/03-domain-users.png) | User accounts in the Corp Users OU; other accounts were later moved to IT |
| [04-dc01-network-configuration.png](Screenshots/04-dc01-network-configuration.png) | Static host-only IP and DNS configuration |
| [05-windows11-domain-membership.png](Screenshots/05-windows11-domain-membership.png) | Windows 11 joined to `corp.local` |
| [06-domain-authentication.png](Screenshots/06-domain-authentication.png) | `whoami` showing `corp\karim` |
| [07-domain-connectivity.png](Screenshots/07-domain-connectivity.png) | Healthy Active Directory secure channel |

## Technical explanation

- **AD DS** stores domain identities, computer objects, group memberships, and authorization-related directory information.
- **DNS** helps domain clients locate domain controllers and their services. Successful domain discovery depends on appropriate DNS configuration, not merely on IP reachability.
- **Domain join** creates a computer account and trust relationship between the workstation and the domain.
- **Domain authentication** differs from a local Windows login: `CORP\Karim` refers to an identity managed by the domain.

## Challenges and lessons

- Distinguished an installation ISO from a Languages and Optional Features ISO.
- Selected **Desktop Experience** rather than Server Core to use graphical AD administration tools.
- Configured host-only and NAT adapters for separate lab and internet connectivity.
- Recovered a Windows 11 VM from a surviving VirtualBox snapshot branch, then verified domain trust after recovery.
- Learned to preserve VM snapshot dependencies and take offline checkpoints before major changes.

## Scope and next steps

This project establishes the infrastructure. OU delegation and Group Policy hardening are documented separately in **Project 3**. Future work can include DNS service records, Kerberos ticket inspection, and Windows authentication event analysis.

## Skills demonstrated

Windows Server 2025 · AD DS · DNS · Domain Join · Domain Authentication · Windows Networking · VirtualBox · Troubleshooting
