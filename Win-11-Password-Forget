#  How to Reset Forgotten Windows Password Using Bootable USB

This guide explains how to reset your forgotten Windows 10/11 password **without losing any data**, using a bootable USB and Command Prompt.

---

## What You Need

- Another computer with internet access
- A USB drive (8 GB or more)
- [Rufus tool](https://rufus.ie) to create a bootable USB
- Windows ISO file from Microsoft

---

##  Step 1: Create a Bootable USB

### 1. Download Windows ISO
- Go to [https://www.microsoft.com/software-download/windows10](https://www.microsoft.com/software-download/windows10)
- Download the **Media Creation Tool**
- Use it to download the Windows ISO file

### 2. Use Rufus to Make USB Bootable
- Open **Rufus**
- Select your USB drive
- Select the downloaded Windows ISO
- Set:
  - **Partition Scheme**: GPT (for UEFI) or MBR (for Legacy BIOS)
- Click **Start**

---

##  Step 2: Boot from USB

1. Insert the USB into the locked PC
2. Turn on the PC and press the **Boot Menu key** (`F12`, `ESC`, `F9`, etc.)
3. Select your USB device to boot
4. When the “Install Windows” screen appears, press **Shift + F10**
   - A **Command Prompt** window will open

---

##  Step 3: Replace On-Screen Keyboard with Command Prompt

In Command Prompt, type:

```bash
move c:\windows\system32\osk.exe c:\
copy c:\windows\system32\cmd.exe c:\windows\system32\osk.exe
```

> This replaces the On-Screen Keyboard button with Command Prompt on the login screen.

---

##  Step 4: Restart and Reset the Password

1. Close everything and restart the computer
2. **Remove the USB** before it boots again
3. On the login screen, click the **On-Screen Keyboard** icon  
   → This opens **Command Prompt**
4. In the prompt, type:

```bash
net user
```

This will list all users.

Then run:

```bash
net user yourusername newpassword
```

Example:

```bash
net user rohit 123456
```

> This sets the password for user `rohit` to `123456`

---

##  Step 5: Restore the Original On-Screen Keyboard

After successful login, boot again from the USB and open Command Prompt. Then run:

```bash
copy c:\osk.exe c:\windows\system32\osk.exe
```

This brings back the original keyboard functionality.

---

##  Done!

You have successfully reset your Windows password without any software or data loss.
