# Zenmap - Network Scanning and Enumeration Lab

## Introduction

Zenmap is the graphical user interface (GUI) for Nmap, a network scanning and security auditing tool. It provides an easy-to-use interface for performing network discovery, port scanning, service and version detection, and OS detection. In this project, Zenmap is used to scan the Metasploitable 2 target in an authorized lab environment and analyze the scan results.

## Objectives

- To understand the basics of Zenmap and GUI-based network scanning.
- To discover active hosts on a network.
- To identify open ports on the target system.
- To detect running services and their versions.
- To identify the operating system of the target machine.
- To analyze and understand Zenmap scan results.
- To gain practical experience with network scanning in an authorized lab environment.

## Requirements

- **Kali Linux** – Used as the main operating system.
- **Zenmap** – Used for GUI-based network scanning.
- **Metasploitable 2** – Used as the target machine.
- **VMware** – Used to create the virtual lab environment.
- **Network Connection** – Required for communication between the virtual machines.
- **Basic Networking Knowledge** – Required to understand IP addresses, ports, and services.

---

## Step 1: Launch Zenmap and Identify Target

In this step, Zenmap is opened and the IP address of the Metasploitable 2 target machine is entered for scanning.

### Target IP

`192.126.52.129`

### Steps

1. Open Zenmap from the Applications menu.
2. Enter `192.126.52.129` in the Target field.
3. Select **Ping scan** from the Profile dropdown.
4. Click the Scan button.
5. Wait for the scan to complete and check the result.

### Purpose

To verify that the Metasploitable 2 target machine is active and reachable on the network.

### Expected Result

Zenmap should display that the target host `192.126.52.129` is up.

### Result

The Metasploitable 2 target was successfully identified and found to be reachable on the network.

### 
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-12-31-16" src="https://github.com/user-attachments/assets/f2fd9fae-da16-4e66-ac56-2273bd9858a8" />


---

## Step 2: Quick Scan

In this step, Zenmap is used to perform a quick scan of the Metasploitable 2 target to identify commonly used open ports and services.

### Target IP

`192.126.52.129`

### Profile

**Quick Scan**

### Steps

1. Open Zenmap.
2. Enter `192.126.52.129` in the Target field.
3. Select **Quick Scan** from the Profile dropdown.
4. Click the Scan button.
5. Wait for the scan to complete.
6. Check the Nmap Output and Ports/Hosts tabs for the results.

### Purpose

To quickly identify open ports and available services on the target machine.

### Result

The scan displays the open ports and services detected on the Metasploitable 2 target.

### Target

**Metasploitable 2 – Authorized Lab Target**

###
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-12-32-36" src="https://github.com/user-attachments/assets/13bbe409-6bcd-4f45-93b1-c41ac7734a47" />
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-12-34-06" src="https://github.com/user-attachments/assets/3ad90ce9-ab24-4678-95ca-fa387b780109" />



---

## Step 3: Intense Scan

In this step, Zenmap is used to perform an intense scan to collect detailed information about the Metasploitable 2 target.

### Target IP

`192.126.52.129`

### Profile

**Intense Scan**

### Steps

1. Open Zenmap.
2. Enter `192.126.52.129` in the Target field.
3. Select **Intense Scan** from the Profile dropdown.
4. Click the Scan button.
5. Wait for the scan to complete.
6. Review the Nmap Output and Ports/Hosts tabs.

### Purpose

To collect detailed information about open ports, running services, service versions, and the operating system.

### Result

The Intense Scan provides detailed information about the Metasploitable 2 target and its running network services.

### Target

**Metasploitable 2 – Authorized Lab Target**

### 
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-12-39-52" src="https://github.com/user-attachments/assets/519927bd-b1b4-46f0-9f8e-489f3689a669" />
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-12-40-21" src="https://github.com/user-attachments/assets/d12c169c-f6e7-4d99-bbf1-5e24082d31b5" />
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-12-40-42" src="https://github.com/user-attachments/assets/61b01e55-2f4d-4d38-ae29-a04bd3a4407b" />

<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-12-40-59" src="https://github.com/user-attachments/assets/8bab376f-6f0c-43a2-b4d9-001d8232ccf9" />
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-13-57-47" src="https://github.com/user-attachments/assets/93fdc7df-90ed-4973-b360-8373f4c4238e" />
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-13-58-05" src="https://github.com/user-attachments/assets/6cd8c16f-884e-496b-b754-0f52fca121f0" />
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-14-22-42" src="https://github.com/user-attachments/assets/0bcaf6d6-17f7-40f9-a046-78756e26c82a" />





---

## Step 4: OS Detection

In this step, Zenmap is used to identify the operating system of the Metasploitable 2 target machine.

### Target IP

`192.126.52.129`

### Profile

**OS Detection**

### Command

```bash
nmap -O 192.126.52.129
```

### Steps

1. Open Zenmap.
2. Enter `192.126.52.129` in the Target field.
3. Select the OS detection profile or use the command `nmap -O 192.126.52.129`.
4. Click the Scan button.
5. Check the Nmap Output tab for OS information.

### Purpose

To identify the operating system running on the target machine.

### Result

Zenmap attempts to identify the operating system and provides the detected OS information.

### Target

**Metasploitable 2 – Authorized Lab Target**

### 
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-14-27-20" src="https://github.com/user-attachments/assets/61b8b9f8-225b-41ea-8a71-72272b71c330" />



---

## Step 5: Regular Scan

In this step, Zenmap is used to perform a regular Nmap scan on the Metasploitable 2 target.

### Target IP

`192.126.52.129`

### Profile

**Regular Scan**

### Steps

1. Open Zenmap.
2. Enter `192.126.52.129` in the Target field.
3. Select **Regular Scan** from the Profile dropdown.
4. Click the Scan button.
5. Wait for the scan to complete.
6. Check the Nmap Output and Ports/Hosts tabs.

### Purpose

To identify open ports and the services available on the target machine using the default Nmap scanning method.

### Result

The Regular Scan displays the open ports and available services detected on the Metasploitable 2 target.

### Target

**Metasploitable 2 – Authorized Lab Target**

### 
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-14-58-28" src="https://github.com/user-attachments/assets/8b1b9774-4c23-496c-a45e-96adad75f191" />

<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-14-28-31" src="https://github.com/user-attachments/assets/5c6777e1-fb93-425f-8049-ddbaeaf1323c" />

---

## Step 6: Quick Scan Plus

In this step, Zenmap is used to perform a Quick Scan Plus on the Metasploitable 2 target to quickly identify commonly used open ports and services.

### Target IP

`192.126.52.129`

### Profile

**Quick Scan Plus**

### Steps

1. Open Zenmap.
2. Enter `192.126.52.129` in the Target field.
3. Select **Quick Scan Plus** from the Profile dropdown.
4. Click the Scan button.
5. Wait for the scan to complete.
6. Check the Nmap Output and Ports/Hosts tabs.

### Purpose

To quickly identify open ports and available services on the target machine.

### Result

Zenmap displays the detected open ports and services on the Metasploitable 2 target.

### Target

**Metasploitable 2 – Authorized Lab Target**

### 
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-14-30-17" src="https://github.com/user-attachments/assets/d68beda5-47f8-45fd-bad2-f68f9177a1e8" />
<img width="1918" height="998" alt="kali-linux-2026 2-vmware-amd64-2026-12-26-14-30-42" src="https://github.com/user-attachments/assets/3dd53e40-fd6f-4da5-9c43-62f356b7b788" />



---

## Step 7: Scan Results Analysis

In this step, the results obtained from different Zenmap scans are reviewed and analyzed to understand the target system.

### Target IP

`192.126.52.129`

### Analysis

- The target host was successfully detected and found to be active.
- Multiple open ports were identified.
- Running network services were detected.
- Service and version information was obtained.
- The operating system was identified as a Linux-based system.
- Different Zenmap scan profiles provided different levels of network information.

### Purpose

To analyze the scan results and understand the open ports, services, and operating system information of the Metasploitable 2 target.

### Result

The Zenmap scans successfully provided useful information about the Metasploitable 2 target and its network services.

---

## Result Summary

Using Zenmap GUI, the target was successfully scanned. The scan displayed the open ports, running services, and service details of the target system. The results were analyzed through the Zenmap graphical interface.

## Conclusion

Using Zenmap GUI, the target system was successfully scanned. The scan helped identify open ports and running services, providing basic information about the target's network security.

---

## Author

**Tejas Kale**

Cyber Security Student

**Project:** Zenmap - Network Scanning and Enumeration Lab
