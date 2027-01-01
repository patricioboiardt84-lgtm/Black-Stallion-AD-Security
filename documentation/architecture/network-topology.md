
# Black Stallion – Network Architecture

## 1. Infrastructure Overview

The Black Stallion laboratory is hosted on a Windows desktop using VMware Workstation.

## 2. Virtual Infrastructure

```mermaid
flowchart TB
    HOST["Physical Desktop<br/>Windows Host"]
    VM["VMware Workstation"]
    
    HOST --> VM

    VM --> DC["BS-DC01<br/>Windows Server 2025<br/>AD DS / DNS / DHCP"]
    VM --> WIN["BS-W11-01<br/>Windows 11<br/>Domain Client"]
    VM --> KALI["BS-KALI01<br/>Kali Linux<br/>Red Team"]
    VM --> WAZUH["BS-WAZUH01<br/>Ubuntu Server<br/>Wazuh SIEM"]
    VM --> UBU["BS-UBU01<br/>Ubuntu Server<br/>Linux Infrastructure"]

    DC <--> WIN
    KALI --> DC
    KALI --> WIN
    DC --> WAZUH
    WIN --> WAZUH
    UBU <--> DC
```

## 3. Known Network Configuration

| Component | Configuration |
|---|---|
| Domain | BlackStallion.Local |
| Domain Controller | BS-DC01 |
| DC IP | 192.168.255.10 |
| DNS | 192.168.255.10 |
| DHCP | BS-DC01 |

## 4. Network Design

The virtual machines will communicate through the configured VMware virtual network.

The final network topology, IP addressing and segmentation will be documented after verification.

## 5. Status

**Status: Initial Architecture – In Progress**
