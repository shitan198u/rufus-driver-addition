# Windows Media Driver Injection Guide (WIM Method)

This guide provides the required PowerShell sequence to directly inject missing Storage (NVMe/VMD) and LAN/WLAN drivers into an existing Rufus-created Windows installation USB.

By servicing both `boot.wim` and `install.wim`, this ensures:

1. **Pre-OS Environment (WinPE):** Storage controllers are recognized during the partition selection phase.
2. **Out-Of-Box Experience (OOBE):** Network hardware initializes immediately for first-boot configurations and domain joins.

## Prerequisites

* A Windows installation USB created via Rufus (NTFS/FAT32).
* Administrative privileges (Elevated PowerShell).
* `install.wim` present in the `sources` directory (ESD files are not supported in this workflow).

## 1. Prepare Workspace & Retrieve Drivers

Define your USB drive letter, set up a temporary mount directory, and clone the target drivers.

```powershell
# Define Variables
$USB = "D:" # Replace with your actual Rufus USB drive letter
$Repo = "C:\storage-lan-drivers"
$MountDir = "C:\wim_mount"

# Clone driver repository
git clone https://github.com/ChrisTitusTech/storage-lan-drivers.git $Repo

# Create mount directory
New-Item -ItemType Directory -Force -Path $MountDir

```

## 2. Service `boot.wim` (Windows Setup Environment)

The `boot.wim` file handles the WinPE setup environment. Index 2 is the standard Windows Setup image. Injecting the `storage` drivers here prevents the "No drives were found" error during installation.

```powershell
# Mount the WinPE setup image
dism /Mount-Image /ImageFile:"$USB\sources\boot.wim" /Index:2 /MountDir:$MountDir

# Inject Storage and Network drivers recursively
dism /Image:$MountDir /Add-Driver /Driver:"$Repo\storage" /Recurse
dism /Image:$MountDir /Add-Driver /Driver:"$Repo\lan" /Recurse

# Commit changes and unmount
dism /Unmount-Image /MountDir:$MountDir /Commit

```

## 3. Service `install.wim` (Target Operating System)

The `install.wim` file contains the actual OS. You must inject the drivers into the specific Windows edition you intend to install (e.g., Windows 11 Pro).

### A. Identify Target Index

Run the following command to map the available Windows editions to their Index numbers:

```powershell
dism /Get-WimInfo /WimFile:"$USB\sources\install.wim"

```

### B. Mount and Inject

Assign your target Index number to the `$TargetIndex` variable based on the output from the previous step.

```powershell
# Set your target OS index (Example: 6 for Windows 11 Pro)
$TargetIndex = 6

# Mount the target OS image
dism /Mount-Image /ImageFile:"$USB\sources\install.wim" /Index:$TargetIndex /MountDir:$MountDir

# Inject Storage and Network drivers recursively
dism /Image:$MountDir /Add-Driver /Driver:"$Repo\storage" /Recurse
dism /Image:$MountDir /Add-Driver /Driver:"$Repo\lan" /Recurse

# Commit changes and unmount
dism /Unmount-Image /MountDir:$MountDir /Commit

```

## Troubleshooting & Cleanup

If a DISM process is interrupted or fails, clear the mount directory. Never manually delete the `$MountDir` contents while the image is mounted.

```powershell
# Discard changes and clear the lock
dism /Unmount-Image /MountDir:$MountDir /Discard
dism /Cleanup-Wim

```