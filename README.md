<<<<<<< HEAD
PS-Audity: Raspberry Pi Powered System Auditor
PS-Audity is a portable, modular PowerShell forensic suite designed to be deployed via a Raspberry Pi USB Gadget (or standard flash drive). It automates the collection of critical system data—including network history, installed software, and USB device logs—running entirely from the external drive without installing agents on the target machine.
Designed for system administrators and security auditors, this tool captures the "state" of a Windows machine and exports zero-dependency HTML reports in seconds.
🚀 Key Features
Plug & Play Audit: Designed to run from a Raspberry Pi configured as a Mass Storage Gadget.
One-Click Execution: The master script (run-audit.ps1) bypasses execution policies locally and orchestrates all sub-modules.
Live Network Forensics: Snapshots active TCP/IP connections and maps them to specific executables using netstat.
Advanced USB Forensics: Uses inline C# injection to parse the Registry (USBSTOR) and calculate exact connect/disconnect timestamps for previously attached storage devices.
WLAN History: Extracts the native Windows Wi-Fi report to show past network connections.
Zero Footprint: Outputs all data to an HTML folder on the external drive; leaves no permanent software on the target.
📂 Repository Structure
/
├── run-audit.ps1            # Master controller script
├── OS_Details.ps1           # Gathers OS version, build, and owner info
├── Software_Installed.ps1   # Scans Registry for installed applications
├── Network_History.ps1      # Captures adapter status & WLAN history
├── Background_Process.ps1   # Maps active network connections to processes
├── User_Access_History.ps1  # Audits Security Event Log for login attempts
├── USB_device_history.ps1   # Forensic analysis of USB usage
└── PS_AUDITY_OUTPUT/        # (Created at runtime) Contains HTML reports

🛠️ Hardware Setup (Raspberry Pi)
To use this effectively as a portable gadget:
Configure Pi as Mass Storage: Set up your Raspberry Pi (Zero W or 4) to act as a USB Mass Storage Gadget using the g_mass_storage module.
Create Backing File: Create a container file (e.g., usb.bin) on the Pi and format it as NTFS or exFAT so Windows can read it.
Load Payload: Mount the container image locally on the Pi and copy all .ps1 files from this repository into the root of the image.
Deploy: Connect the Pi to the target PC via the USB data port. It will appear as a standard USB drive.
(Note: This suite also works perfectly on a standard USB flash drive.)
⚡ Usage
Insert the Raspberry Pi (or USB drive) into the target Windows machine.
Navigate to the drive in File Explorer.
Right-click run-audit.ps1 and select Run with PowerShell.
Note: Administrator privileges are required to access Security Event Logs and specific Netstat flags.
The script will automatically:
Set the Execution Policy to Bypass for the current process.
Create the output directory .\PS_AUDITY_OUTPUT.
Execute all audit modules sequentially.
Wait for the message: "AUDIT COMPLETE. All reports saved.".
Open the PS_AUDITY_OUTPUT folder to view the HTML reports.
📊 Generated Reports
OS_Details.html: System architecture, boot time, and owner info.
Software_Installed.html: Full inventory of installed applications and versions.
Network_Connections.html: Active connections mapped to PIDs and Executables.
Network_History.html: Adapter status and historical Wi-Fi connections.
USB_History.html: Timeline of every USB storage device ever connected to the host.
User_Access_History.html: Recent failed login attempts and explicit credential usage (Event IDs 4625, 4648).
⚠️ Disclaimer
This tool is intended for authorized system administration, auditing, and educational purposes only. The user is responsible for ensuring they have permission to audit the target machine.
📄 License
This project is licensed under the MIT License.
=======
# Remote-Audit-Tool
A portable PowerShell forensic suite designed for Raspberry Pi USB gadgets. Automatically captures OS details, installed software, network history, active connections, and security logs upon insertion. Features advanced USB registry forensics via C# injection. Generates instant, zero-dependency HTML reports. No installation required; plug &amp; pla
>>>>>>> 4d0389e3eb231473344879c31957be88f669be9f
