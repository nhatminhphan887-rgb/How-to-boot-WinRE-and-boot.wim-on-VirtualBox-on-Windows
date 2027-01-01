# How-to-boot-WinRE-and-boot.wim-on-VirtualBox-on-Windows
This a tutorial for booting WinRE and boot.wim on VirtualBox for Windows. Not VmWare or Parallels Desktop.

> **Note:** If you're a fan of VMware or Parallels Desktop: No tutorial here — **Only VirtualBox**.

---

## Table of Contents

1. [Windows Recovery Environment (WinRE)](#1-windows-recovery-environment-winre)
2. [Windows Setup Window (`boot.wim`)](#2-windows-setup-window-bootwim)

---

## 1. Windows Recovery Environment (WinRE)

### Part 1: Find `winre.wim`

1. Press `Win + X` and select **Disk Management**.
2. Locate the partition labeled **"Recovery partition"** that is marked as Hidden.
3. Close Disk Management.
4. Open **Command Prompt as Administrator**.
5. Type `diskpart` and press **Enter**, then type `list volume` and press **Enter** to identify the partition.
6. Once you have identified the volume number for the Recovery partition, run the following commands:

```bat
select disk 0
select volume <Volume number of the identified Recovery partition>
assign letter=R
exit
```

7. Switch to the `R:` drive and take ownership of the Recovery files:

```bat
R:
takeown /f "R:" /r /d y
icacls "R:" /grant administrators:F /T
takeown /f "Recovery" /r /d y
icacls "Recovery" /grant administrators:F /T
takeown /f "WindowsRE" /r /d y
icacls "WindowsRE" /grant administrators:F /T
exit
```

 8. Press `Win + E` to open **File Explorer**.
 9. Click on the **View** tab below the address bar.
10. Select **View** again and ensure **Hidden items** is checked.
11. Click the three dots (`...`) next to View and select **Options**.
12. Go to the **View** tab in the Folder Options window.
13. Uncheck **"Hide protected operating system files (Recommended)"**.
14. Click **OK** on the warning, then click **OK** again.
15. Navigate to `R:\Recovery\WindowsRE` — you will see `winre.wim`.

---

### Part 2: Make Bootable `winre.wim` for VirtualBox

#### A. Prepare the Boot Folder Structure

 1. Press `Win + E` to open **File Explorer**.
 2. Go to the `D:` drive (or another drive with free space; avoid `C:`).
 3. Create a new folder named `winre_boot`.
 4. Inside `winre_boot`, create two subfolders: `EFI` and `source`.
 5. Inside `EFI`, create two subfolders: `BOOT` and `Microsoft`.
 6. Inside `Microsoft`, create a subfolder named `Boot`.
 7. Copy `winre.wim` from `R:\Recovery\WindowsRE` and paste it into `D:\winre_boot\source`.
 8. Copy `bootmgfw.efi` from `C:\Windows\Boot\EFI` and paste it into `D:\winre_boot\EFI\BOOT`.
 9. In `D:\winre_boot\EFI\BOOT`, make a copy of `bootmgfw.efi` and rename the copy to `BOOTX64.efi`.

    > **Note:** Ensure that **both** `bootmgfw.efi` and `BOOTX64.efi` are present in `EFI\BOOT`.
10. Copy `boot.sdi` from `R:\Recovery\WindowsRE` and paste it into `D:\winre_boot\EFI\Microsoft\Boot`.

#### B. Create the `BCD` Store for `winre.wim`

1. Open **Command Prompt as Administrator** and run:

```bat
rmdir /s /q D:\BCD_NEW
mkdir D:\BCD_NEW
bcdedit /createstore D:\BCD_NEW\BCD

bcdedit /store D:\BCD_NEW\BCD /create {bootmgr} /d "Windows Boot Manager"
bcdedit /store D:\BCD_NEW\BCD /set {bootmgr} device boot
bcdedit /store D:\BCD_NEW\BCD /set {bootmgr} path \EFI\Microsoft\Boot\bootmgfw.efi
bcdedit /store D:\BCD_NEW\BCD /set {bootmgr} timeout 5

bcdedit /store D:\BCD_NEW\BCD /create {ramdiskoptions} /d "Ramdisk Options"
bcdedit /store D:\BCD_NEW\BCD /set {ramdiskoptions} ramdisksdidevice boot
bcdedit /store D:\BCD_NEW\BCD /set {ramdiskoptions} ramdisksdipath \EFI\Microsoft\Boot\boot.sdi

bcdedit /store D:\BCD_NEW\BCD /create /application osloader /d "WinRE Recovery"
```

2. Copy the GUID string `{xxxxxxxx-...}` that appears, and replace `{GUID}` in the commands below:

```bat
bcdedit /store D:\BCD_NEW\BCD /set {GUID} device ramdisk=[boot]\source\winre.wim,{ramdiskoptions}
bcdedit /store D:\BCD_NEW\BCD /set {GUID} path \Windows\system32\winload.efi
bcdedit /store D:\BCD_NEW\BCD /set {GUID} osdevice ramdisk=[boot]\source\winre.wim,{ramdiskoptions}
bcdedit /store D:\BCD_NEW\BCD /set {GUID} systemroot \Windows
bcdedit /store D:\BCD_NEW\BCD /set {GUID} detecthal Yes
bcdedit /store D:\BCD_NEW\BCD /set {GUID} winpe Yes
bcdedit /store D:\BCD_NEW\BCD /displayorder {GUID} /addlast
bcdedit /store D:\BCD_NEW\BCD /default {GUID}
```

> **Verify:** Run the command below and confirm it shows `ramdisk=[boot]\source\winre.wim`:
>
> ```bat
> bcdedit /store D:\BCD_NEW\BCD /enum all
> ```

#### C. Copy `BCD` into the Boot Folder

1. Copy the `BCD` file from `D:\BCD_NEW`.
2. Paste it into `D:\winre_boot\EFI\Microsoft\Boot\`.
3. *(Optional)* Delete `D:\BCD_NEW` after copying.

**Final structure check:**

* `winre_boot\source\winre.wim`
* `winre_boot\EFI\BOOT\bootmgfw.efi` and `BOOTX64.efi`
* `winre_boot\EFI\Microsoft\Boot\boot.sdi` and `BCD`

---

### Part 3: Build the VirtualBox Disk (`.vdi`)

1. Open **Command Prompt as Administrator** and run:

```bat
diskpart
```

Inside `diskpart`, enter:

```text
create vdisk file="D:\winre_boot.vhdx" maximum=1536 type=expandable
attach vdisk
convert gpt
create partition primary
format fs=fat32 quick label="WINRE_BOOTABLE"
assign letter=K
exit
```

Copy the files into the virtual disk:

```bat
robocopy D:\winre_boot K:\ /E /R:1 /W:1
```

Detach the virtual disk:

```bat
diskpart
```

```text
select vdisk file="D:\winre_boot.vhdx"
detach vdisk
exit
```

Convert `.vhdx` to `.vdi` for VirtualBox:

```bat
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" clonemedium disk "D:\winre_boot.vhdx" "D:\winre_boot.vdi" --format VDI
exit
```

> **Bonus (Optional):** If you want to hide/protect the Recovery partition again:
>
> ```bat
> diskpart
> select disk 0
> select volume <Volume number of the identified Recovery partition>
> remove letter=R
> exit
> ```
>
> You can also delete `D:\winre_boot.vhdx` after converting to `.vdi`.

---

### Part 4: Boot WinRE on VirtualBox

 1. Open **VirtualBox** and click **New**.
 2. Name your VM and choose the VM folder.
 3. Set **OS** to `Windows` and **Version** to `Windows 11 (64-bit)`.
 4. Set **Base Memory** to `4096 MB` and check **Use EFI**.
 5. Select **Use an Existing Virtual Hard Disk File** and choose `winre_boot.vdi`.
 6. Click **Finish**, then click **Settings**.
 7. Go to the **System** tab and check **Hardware Clock in UTC**.
 8. Uncheck **Enable EFI**, check **Optical** (optional), and uncheck **Floppy** (optional).
 9. Re-check **Enable EFI** and click **OK**.
10. Click **Start** to boot WinRE on VirtualBox.

---

## 2. Windows Setup Window (`boot.wim`)

> **Note:** If you removed the `R:` drive letter earlier and need it back to copy `boot.sdi`, run:
>
> ```bat
> diskpart
> select disk 0
> select volume <Volume number of the identified Recovery partition>
> assign letter=R
> exit
> ```
>
> Then take ownership again:
>
> ```bat
> R:
> takeown /f "R:" /r /d y
> icacls "R:" /grant administrators:F /T
> takeown /f "Recovery" /r /d y
> icacls "Recovery" /grant administrators:F /T
> takeown /f "WindowsRE" /r /d y
> icacls "WindowsRE" /grant administrators:F /T
> exit
> ```

---

### Part 1: Extract `boot.wim`

1. Download the Windows 11 ISO from the official Microsoft page: https://www.microsoft.com/en-us/software-download/windows11
2. Download and install 7-Zip: https://www.7-zip.org/
3. Create a temporary folder named `D:\boot_temp_place` (or any name you prefer).
4. Right-click the Windows 11 ISO file and choose **Open with** → **7-Zip File Manager**.
5. Navigate to the **`sources`** folder, click the **Size** column header, right-click `boot.wim`, and select **Copy to...**
6. Enter `D:\boot_temp_place` and click **OK**.
7. Close 7-Zip File Manager.

> **Short version:** Copy `boot.wim` from the `sources` folder of the ISO to `D:\boot_wim\source`.

---

### Part 2: Make Bootable `boot.wim` for VirtualBox

#### A. Prepare the Boot Folder Structure

 1. Press `Win + E` to open **File Explorer**.
 2. Go to the `D:` drive (or another drive with free space; avoid `C:`).
 3. Create a new folder named `boot_wim`.
 4. Inside `boot_wim`, create two subfolders: `EFI` and `source`.
 5. Inside `EFI`, create two subfolders: `BOOT` and `Microsoft`.
 6. Inside `Microsoft`, create a subfolder named `Boot`.
 7. Copy `boot.wim` from `D:\boot_temp_place` and paste it into `D:\boot_wim\source`.
 8. Copy `bootmgfw.efi` from `C:\Windows\Boot\EFI` and paste it into `D:\boot_wim\EFI\BOOT`.
 9. In `D:\boot_wim\EFI\BOOT`, make a copy of `bootmgfw.efi` and rename the copy to `BOOTX64.efi`.

    > **Note:** Ensure that **both** `bootmgfw.efi` and `BOOTX64.efi` are present in `EFI\BOOT`.
10. Copy `boot.sdi` from `R:\Recovery\WindowsRE` and paste it into `D:\boot_wim\EFI\Microsoft\Boot`.

#### B. Create the `BCD` Store for `boot.wim`

1. Open **Command Prompt as Administrator** and run:

```bat
mkdir D:\BCD_BOOTWIM
bcdedit /createstore D:\BCD_BOOTWIM\BCD

bcdedit /store D:\BCD_BOOTWIM\BCD /create {bootmgr} /d "Windows Boot Manager"
bcdedit /store D:\BCD_BOOTWIM\BCD /set {bootmgr} device boot
bcdedit /store D:\BCD_BOOTWIM\BCD /set {bootmgr} path \EFI\Microsoft\Boot\bootmgfw.efi
bcdedit /store D:\BCD_BOOTWIM\BCD /set {bootmgr} timeout 5

bcdedit /store D:\BCD_BOOTWIM\BCD /create {ramdiskoptions} /d "Ramdisk Options"
bcdedit /store D:\BCD_BOOTWIM\BCD /set {ramdiskoptions} ramdisksdidevice boot
bcdedit /store D:\BCD_BOOTWIM\BCD /set {ramdiskoptions} ramdisksdipath \EFI\Microsoft\Boot\boot.sdi

bcdedit /store D:\BCD_BOOTWIM\BCD /create /application osloader /d "Windows Setup / Boot.wim"
```

2. Copy the GUID string `{xxxxxxxx-...}` that appears, and replace `{GUID}` in the commands below:

```bat
bcdedit /store D:\BCD_BOOTWIM\BCD /set {GUID} device ramdisk=[boot]\source\boot.wim,{ramdiskoptions}
bcdedit /store D:\BCD_BOOTWIM\BCD /set {GUID} path \Windows\system32\winload.efi
bcdedit /store D:\BCD_BOOTWIM\BCD /set {GUID} osdevice ramdisk=[boot]\source\boot.wim,{ramdiskoptions}
bcdedit /store D:\BCD_BOOTWIM\BCD /set {GUID} systemroot \Windows
bcdedit /store D:\BCD_BOOTWIM\BCD /set {GUID} detecthal Yes
bcdedit /store D:\BCD_BOOTWIM\BCD /set {GUID} winpe Yes
bcdedit /store D:\BCD_BOOTWIM\BCD /displayorder {GUID} /addlast
bcdedit /store D:\BCD_BOOTWIM\BCD /default {GUID}
```

> **Verify:** Run the command below and confirm it shows `ramdisk=[boot]\source\boot.wim`:
>
> ```bat
> bcdedit /store D:\BCD_BOOTWIM\BCD /enum all
> ```

#### C. Copy `BCD` into the Boot Folder

1. Copy the `BCD` file from `D:\BCD_BOOTWIM`.
2. Paste it into `D:\boot_wim\EFI\Microsoft\Boot\`.
3. *(Optional)* Delete `D:\BCD_BOOTWIM` after copying.

**Final structure check:**

* `boot_wim\source\boot.wim`
* `boot_wim\EFI\BOOT\bootmgfw.efi` and `BOOTX64.efi`
* `boot_wim\EFI\Microsoft\Boot\boot.sdi` and `BCD`

---

### Part 3: Build the VirtualBox Disk (`.vdi`)

1. Open **Command Prompt as Administrator** and run:

```bat
diskpart
```

Inside `diskpart`, enter:

```text
create vdisk file="D:\boot_wim.vhdx" maximum=1536 type=expandable
attach vdisk
convert gpt
create partition primary
format fs=fat32 quick label="BOOT_WIM_BOOTABLE"
assign letter=K
exit
```

Copy the files into the virtual disk:

```bat
robocopy D:\boot_wim K:\ /E /R:1 /W:1
```

Detach the virtual disk:

```bat
diskpart
```

```text
select vdisk file="D:\boot_wim.vhdx"
detach vdisk
exit
```

Convert `.vhdx` to `.vdi` for VirtualBox:

```bat
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" clonemedium disk "D:\boot_wim.vhdx" "D:\boot_wim.vdi" --format VDI
exit
```

> **Bonus (Optional):** If you want to hide/protect the Recovery partition again:
>
> ```bat
> diskpart
> select disk 0
> select volume <Volume number of the identified Recovery partition>
> remove letter=R
> exit
> ```
>
> You can also delete `D:\boot_wim.vhdx` after converting to `.vdi`.

---

### Part 4: Boot Windows Setup on VirtualBox

 1. Open **VirtualBox** and click **New**.
 2. Name your VM and choose the VM folder.
 3. Set **OS** to `Windows` and **Version** to `Windows 11 (64-bit)`.
 4. Set **Base Memory** to `4096 MB` and check **Use EFI**.
 5. Select **Use an Existing Virtual Hard Disk File** and choose `boot_wim.vdi`.
 6. Click **Finish**, then click **Settings**.
 7. Go to the **System** tab and check **Hardware Clock in UTC**.
 8. Uncheck **Enable EFI**, check **Optical** (optional), and uncheck **Floppy** (optional).
 9. Re-check **Enable EFI** and click **OK**.
10. Click **Start** to boot Windows Setup on VirtualBox.

---

## Credits

* **Tutorial by:** gll1
* **Subscribe & Explore:** [@gll1_everything](https://www.youtube.com/@gll1_everything) on YouTube
* **Created:** 3:13 PM, 1/1/2027

Proof: Please take a look at my attached file.
![WinRE running on VirtualBox](assets/Proof_of_winre.png)
![WinRE running on VirtualBox with File Explorer](assets/Proof_of_winre_2.png)
![Windows 11 Setup running on VirtualBox](assets/Proof_of_bootwim.png)
![Windows 11 Setup running on VirtualBox with File Explorer](assets/Proof_of_bootwim_2.png)
![Both of WinRE and Windows 11 setup running on VirtualBox](assets/Proof_of_winre_and_bootwim.png)

Hope you enjoy and succeed!
