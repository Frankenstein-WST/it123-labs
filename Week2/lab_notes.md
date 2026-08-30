# 🖥️ IT 123 – Week 2 Laboratory Notes

> **Student:** Franco B. Marcelo  
> **Program:** BSIT, Bicol University Polangui Campus  
> **Assessment:** Lab Report 1 (First Graded Lab Assessment)

---

**Virtual Machine Configuration Summary**

| Component | Specification |
| :--- | :--- |
| **Hypervisor** | VMware Workstation 17 Pro |
| **Operating System** | Ubuntu Server 22.04 LTS (64-bit) |
| **RAM Allocation** | 4096 MB (4 GB) |
| **CPU Cores** | 2 Cores |
| **Storage** | 30 GB (Single File) |
| **Network Interface** | NAT |

---

**Documented Installation Steps**

1. **VM Creation:** Configured a new Linux Virtual Machine in VMware Workstation, purposefully bypassing the "Easy Install" feature to maintain full manual control over the deployment.
2. **Resource Allocation:** Allocated 4096 MB of RAM and 2 CPU cores to guarantee stable system performance.
3. **Storage Setup:** Provisioned a 30 GB virtual disk, explicitly configured to store as a single file on the host drive.
4. **OS Initialization:** Booted the Ubuntu Server `.iso`, selected the English localization, and verified the NAT interface successfully acquired a valid IP address.
5. **Profile Configuration:** Generated a custom user profile named `franco`, actively avoiding the default `admin` credential to prevent system reservation conflicts.
6. **SSH Configuration:** Authorized the installation of **OpenSSH Server** to fulfill the requirement for upcoming remote access and routing laboratories.
7. **Finalization:** Bypassed optional server snaps, rebooted the finalized system, and successfully authenticated at the terminal interface.

---

**Laboratory Evidence**

**VM Settings Screen**  
![VMware Settings](Screenshot%202026-08-27%20053750.png)

**Successful OS Login**  
![Terminal Login](Screenshot%202026-08-27%20060814.png)