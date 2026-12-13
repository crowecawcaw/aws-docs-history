

This guide provides documentation for AWS Wickr. For Wickr Enterprise, which is the on-premises version of Wickr, see [Enterprise Administration Guide](https://docs.aws.amazon.com/wickr/latest/enterpriseadminguide/what-is-wickr.html).

# Troubleshoot secure storage errors

This section helps you troubleshoot the secure storage boxes and error codes that the Wickr desktop client shows at start. It covers the following topics.

Wickr desktop uses your computer's secure storage: Keychain on macOS, Credential Manager on Windows, or a keyring on Linux. If secure storage is locked, turned off, or doesn't answer, Wickr shows one of the boxes on this page. Each section shows how to fix it.

**Topics**
+ [Before you begin](#troubleshoot-secure-storage-before)
+ [Error codes](#troubleshoot-secure-storage-codes)
+ [Wickr data folder](#troubleshoot-secure-storage-folders)

## Before you begin
<a name="troubleshoot-secure-storage-before"></a>

The error code appears in the error box, for example `KS-V-26`. The letters (`KS-V`) name the section to read.

## Error codes
<a name="troubleshoot-secure-storage-codes"></a>

The following table lists each error code, the box that shows it, and what it means.


| Code | Box | What it means | 
| --- | --- | --- | 
| [No code](#ks-wait) | Waiting for Secure Storage | Wickr is waiting for secure storage. | 
| [KS-N](#ks-n) | Secure Storage Not Available | Wickr works without the extra protection of secure storage. | 
| [KS-K](#ks-k) | Wickr Can't Start | Secure storage is locked or didn't answer. | 
| [KS-M](#ks-m) | Wickr Can't Start | Wickr isn't set up in this computer's secure storage. | 
| [KS-F](#ks-f) | Wickr Can't Start | Wickr can't read what it needs to start. | 
| [KS-V](#ks-v) | Wickr Can't Start | A Wickr file is damaged. | 
| [KS-I](#ks-i) | Wickr Can't Start | Wickr can't read a file. | 
| [KS-A, KS-B, KS-C](#ks-a) | Wickr Can't Start | Wickr couldn't finish its first setup. | 
| [KS-D, KS-W](#ks-d) | Can't Open Messages on This Computer | Wickr can't open messages after you sign in with single sign-on (SSO). | 

### Waiting for secure storage
<a name="ks-wait"></a>

Wickr is waiting for your computer's secure storage before it can start. Try the following steps in order.

1. **Answer the system window.** The Wickr window may hide it.
   + On macOS, press Command-Tab or open Mission Control. Choose **Allow**, and type your Mac password if asked.
   + On Linux, find the **Unlock Keyring** or **KDE Wallet** window, and type your login password.

1. **Wait a minute.** If your computer just woke from sleep, the box closes by itself.

1. **Restart Wickr, then your computer.**

After 90 seconds, Wickr shows a box with an error code. See the section for that code.

### KS-N (Storage unavailable)
<a name="ks-n"></a>

Wickr shows **Secure Storage Not Available** with this code. Wickr still works, but without the extra protection that secure storage gives. To fix it, follow the steps for your computer.

**macOS**

1. Restart your Mac, and then open Wickr.

1. If the box still shows, install the latest Wickr from your organization's download over the current one. Don't uninstall first.

**Windows**

1. Sign out of Windows, and then sign back in.

1. Open Wickr from the **Start** menu or its desktop icon. Don't right-click it and choose **Run as administrator**.

**Linux**

1. Turn on a keyring. On GNOME, open **Passwords and Keys** and unlock the **Login** keyring. On KDE, open **System Settings**, **KDE Wallet**, and turn on **Enable the KDE wallet subsystem**.

1. Let the Wickr snap use the keyring. Open a terminal and run the following commands. In the second command, replace `{{snap-name}}` with the snap name that the first command shows, for example `wickrpro`.

   ```
   snap list | grep -i wickr
   sudo snap connect {{snap-name}}:password-manager-service
   ```

1. Restart Wickr.

### KS-K (Storage locked)
<a name="ks-k"></a>

Wickr shows **Wickr Can't Start** with this code. Most often, secure storage is locked or didn't answer.

1. Choose **Restart Wickr**. Try it a few times.

1. **Unlock secure storage, then restart Wickr.**
   + **macOS:** If a window asks for your keychain password, type your Mac password. If you changed your Mac password recently, try the old one. If no window shows, open **Keychain Access**, right-click **login**, and choose **Lock Keychain "login"**. Right-click it again, choose **Unlock Keychain "login"**, and type your Mac password.
   + **Windows:** Open Wickr from the **Start** menu, not with **Run as administrator**.
   + **Linux:** Unlock the **Login** keyring in **Passwords and Keys**, or open KDE Wallet. For the snap, connect it as in [KS-N (Storage unavailable)](#ks-n).

1. **Sign out of your computer and sign back in.** Don't only lock the screen.

1. **Restart your computer.**

If Wickr still can't start, use the second button in the box. The box shows **Re-login** if you sign in with a password, or **Reset** if you sign in with SSO.

**Warning**  
Reset permanently deletes the messages and files stored on this computer. Your account, contacts, and rooms are kept. If you use Wickr on another device, you can sync your messages back from it. For more information, see [AWS Wickr Device sync](device-sync.md).
+ **Re-login**: Sign in again with your Wickr password.
+ **Reset**: Use it only after steps 1 to 4 didn't help.

### KS-M (Not set up)
<a name="ks-m"></a>

Wickr shows **Wickr Can't Start** with this code. Wickr isn't set up in this computer's secure storage. This usually happens on a new or reinstalled computer. Try the following steps in order.

1. Choose **Restart Wickr**. If the code ends in `-0`, also restart your computer.

1. **Linux: go back to your usual desktop.** If you switched between KDE and GNOME, sign in to the one you used before.

If Wickr still can't start, use the second button in the box. The box shows **Re-login** if you sign in with a password, or **Reset** if you sign in with SSO.

**Warning**  
Reset permanently deletes the messages and files stored on this computer. Your account, contacts, and rooms are kept. If you use Wickr on another device, you can sync your messages back from it. For more information, see [AWS Wickr Device sync](device-sync.md).
+ **Re-login**: Sign in again with your Wickr password.
+ **Reset**: Use it after you sign in to Wickr on your old computer or another device, so you can sync your messages back.

### KS-F (Can't read data)
<a name="ks-f"></a>

Wickr shows **Wickr Can't Start** with this code. Wickr can't read what it needs to start. Antivirus might have deleted or quarantined a Wickr file. Try the following steps in order.

1. Choose **Restart Wickr**.

1. **Restore the file from antivirus.** If your antivirus moved a Wickr file, restore it from quarantine.

1. **Fix secure storage.** Follow the steps for your computer in [KS-N (Storage unavailable)](#ks-n).

1. **Restart your computer.**

If Wickr still can't start, use the second button in the box. The box shows **Re-login** if you sign in with a password, or **Reset** if you sign in with SSO.

**Warning**  
Reset permanently deletes the messages and files stored on this computer. Your account, contacts, and rooms are kept. If you use Wickr on another device, you can sync your messages back from it. For more information, see [AWS Wickr Device sync](device-sync.md).
+ **Re-login**: Sign in again with your Wickr password.
+ **Reset**: Use it only after the steps above didn't help.

### KS-V (File damaged)
<a name="ks-v"></a>

Wickr shows **Wickr Can't Start** with this code. A Wickr file is damaged, or a restore from a backup might have replaced it. Try the following steps in order.

1. Choose **Restart Wickr**.

1. **Restart your computer.**

If Wickr still can't start, use the second button in the box. The box shows **Re-login** if you sign in with a password, or **Reset** if you sign in with SSO.

**Warning**  
Reset permanently deletes the messages and files stored on this computer. Your account, contacts, and rooms are kept. If you use Wickr on another device, you can sync your messages back from it. For more information, see [AWS Wickr Device sync](device-sync.md).
+ **Re-login**: Sign in again with your Wickr password.
+ **Reset**: Use it only after the steps above didn't help.

### KS-I (File unreadable)
<a name="ks-i"></a>

Wickr shows **Wickr Can't Start** with this code. Another program may be using a Wickr file, or the disk has a problem. Try the following steps in order.

1. Choose **Restart Wickr**.

1. **Restart your computer.**

1. **Free some disk space on your computer.**

1. **Reinstall Wickr over the current version.** Do this only if the code ends in `-0`. Don't uninstall first.

### KS-A, KS-B, KS-C (Setup failed)
<a name="ks-a"></a>

<a name="ks-b"></a>

<a name="ks-c"></a>

Wickr shows **Wickr Can't Start** with one of these codes. Wickr couldn't finish its first setup. Try the following steps in order.

1. Choose **Restart Wickr**.

1. **Restart your computer.**

1. **Free some disk space on your computer.**

1. **For KS-B, fix secure storage.** Follow the steps for your computer in [KS-N (Storage unavailable)](#ks-n).

1. **Reinstall Wickr over the current version.** Do this only if the code ends in `-0`. Don't uninstall first.

### KS-D, KS-W (Messages unavailable)
<a name="ks-d"></a>

<a name="ks-w"></a>

Wickr shows **Can't Open Messages on This Computer** with one of these codes after you sign in with SSO. Try the following steps in order.

1. **Quit Wickr and open it again.**

1. **Restart your computer.**

1. **For KS-W, free some disk space.**

1. **Reset Wickr on the sign-in page.** On AWS Wickr and AWS WickrGov, use the back button. On Wickr Enterprise, choose **Reset App**.

**Warning**  
Reset permanently deletes the messages and files stored on this computer. Your account, contacts, and rooms are kept. If you use Wickr on another device, you can sync your messages back from it. For more information, see [AWS Wickr Device sync](device-sync.md).

## Wickr data folder
<a name="troubleshoot-secure-storage-folders"></a>

The Wickr data files are in the following folders:
+ **macOS:** `~/Library/Application Support/Wickr, LLC/`
+ **Windows:** `%LOCALAPPDATA%\Wickr, LLC\`
+ **Linux (snap):** `~/snap/{{snap-name}}/current/.local/share/Wickr, LLC/`

Replace {{snap-name}} with your Wickr snap name, for example `wickrpro`. In that folder, open the folder for your app: `WickrPro` (AWS Wickr), `AWSWickrGov` (AWS WickrGov), or `WickrEnterprise`.