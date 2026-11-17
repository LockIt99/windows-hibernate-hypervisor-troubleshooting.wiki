# Hibernate: An internal system component has disabled hibernation. Hypervisor

> **Issue:** Windows 11 reports `An internal system component has disabled hibernation. Hypervisor` when checking supported sleep states with `powercfg /a`.
>
> **Observed resolution on the test machine:** Disable Memory Integrity, disable Virtualization-Based Security (VBS), prevent the Windows hypervisor from launching at boot, restart, and then enable a full hibernation file. Hibernate and Fast Startup then became available in Windows power settings.
>
> **Important:** This is a documented troubleshooting result from one Windows 11 configuration, not a universal promise that every Windows 11 PC needs all three settings disabled. Disabling the hypervisor also makes WSL 2 and Docker Desktop's WSL 2 backend unavailable until the hypervisor is re-enabled.

## Table of contents

- [1. Goal](#1-goal)
- [2. Test environment (anonymized)](#2-test-environment-anonymized)
- [3. The error and symptoms](#3-the-error-and-symptoms)
- [4. Understand the three related components](#4-understand-the-three-related-components)
- [5. Investigation: how the cause was narrowed down](#5-investigation-how-the-cause-was-narrowed-down)
- [6. Working configuration: enable Hibernate and Fast Startup](#6-working-configuration-enable-hibernate-and-fast-startup)
- [7. Verify the result](#7-verify-the-result)
- [8. Trade-offs and how to restore WSL 2 / Docker](#8-trade-offs-and-how-to-restore-wsl-2--docker)
- [9. Troubleshooting notes](#9-troubleshooting-notes)
- [10. Summary](#10-summary)
- [References](#references)

## 1. Goal

The goal was to make **Hibernate and Fast Startup available in Windows 11** while retaining the ability to use WSL 2 and Docker Desktop when needed.

The machine already had a full hibernation file configured, but Windows still reported that hibernation was unavailable. The Power Options interface did not offer the expected Hibernate and Fast Startup choices.

The key lesson from this investigation is that **having `hiberfil.sys` on the system drive does not prove that Windows can currently enter Hibernate**. Windows can have hibernation configured in the registry and have a hibernation file present, while `powercfg /a` still reports that an active system component prevents the sleep state.

## 2. Test environment (anonymized)

The following is the relevant configuration of the test machine. Unique device and user identifiers have deliberately been omitted.

| Item | Configuration |
|---|---|
| Operating system | Windows 11 Pro, x64 |
| Hardware class | Laptop with an AMD Ryzen PRO processor |
| Memory and storage | 32 GB RAM; NVMe SSD |
| Firmware power model | Modern Standby / `S0 Low Power Idle (Network Connected)` |
| WSL | WSL enabled; WSL 2 distribution(s) present |
| Virtualization Platform | Virtual Machine Platform enabled |
| Docker | Docker Desktop using its WSL 2 backend |
| Full Hyper-V role | Not installed/enabled as a Windows optional feature |
| Initial hypervisor boot setting | `hypervisorlaunchtype Auto` |
| Initial VBS status | Enabled and running |
| Initial Memory Integrity status | Enabled and running |
| Initial hibernation file | Full hibernation file configured, approximately 12.49 GiB on this 32 GB system |

The test machine supported Modern Standby (`S0 Low Power Idle`). Firmware did not expose the traditional `S1`, `S2`, or `S3` sleep states. This matters because **Hybrid Sleep requires an S1-S3 sleep state** and therefore remained unavailable for a separate reason. It is not the same issue as Hibernate being blocked by the hypervisor. [Microsoft: System power states](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states).

## 3. The error and symptoms

Running the following command in an elevated PowerShell or Command Prompt displayed the problem:

```powershell
powercfg /a
```

The relevant part of the output was:

```text
The following sleep states are available on this system:
    Standby (S0 Low Power Idle) Network Connected

The following sleep states are not available on this system:
    Hibernate
        An internal system component has disabled hibernation.
            Hypervisor

    Hybrid Sleep
        Standby (S3) is not available.
        Hibernation is not available.
        The hypervisor does not support this standby state.

    Fast Startup
        Hibernation is not available.
```

The wording is significant: Windows explicitly named **Hypervisor** as the reason Hibernate was unavailable. Fast Startup was unavailable as a downstream consequence because the required hibernation support was unavailable.

Other observations during the investigation:

- `C:\hiberfil.sys` existed and was approximately 12.49 GiB.
- The hibernation registry settings showed hibernation enabled and the file type set to full.
- The full Hyper-V role was not enabled in Windows Features, but the Windows hypervisor was nevertheless running.
- WSL 2 and Virtual Machine Platform were enabled.
- `HiberbootEnabled` was `0` during one diagnostic check. This is a Fast Startup-related setting, but changing that value alone does not remove a hypervisor restriction. First make sure Hibernate is genuinely available.

## 4. Understand the three related components

These three settings were the main components involved in the successful configuration. They are related, but they are **not three independent causes proven by separate A/B tests**.

### 4.1 Windows hypervisor (`hypervisorlaunchtype`)

The Windows hypervisor is the virtualization layer used by Hyper-V-based capabilities. WSL 2 and Docker Desktop's WSL 2 backend depend on this virtualization infrastructure.

The boot configuration value controls whether Windows launches the hypervisor:

- `Auto` — Windows is allowed to launch the hypervisor during startup.
- `Off` — Windows does not launch the hypervisor during startup.

The test machine initially had `hypervisorlaunchtype Auto`, and this command confirmed that the hypervisor was actually running:

```powershell
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
```

Output:

```text
True
```

The key working change was:

```powershell
bcdedit /set hypervisorlaunchtype off
```

This is the decisive change in the reported fix: it prevents the Windows hypervisor from launching at the next boot. Microsoft documents the `Off` and `Auto` values in its [BCDEdit /set reference](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit--set).

### 4.2 Virtualization-Based Security (VBS)

VBS is a Windows security capability that uses the Windows hypervisor to create an isolated environment for security functions. VBS is not the same thing as the full Hyper-V role shown in Windows Features.

The investigation found:

```text
VirtualizationBasedSecurityStatus : 2
```

For `Win32_DeviceGuard`, status `2` indicates VBS was enabled and running.

The VBS policy is located in Local Group Policy Editor:

```text
Computer Configuration
  > Administrative Templates
    > System
      > Device Guard
        > Turn On Virtualization Based Security
```

For the tested Hibernate-oriented configuration, this policy was set to **Disabled**.

Microsoft documents this policy and its Device Guard policy mapping in its [DeviceGuard Policy CSP reference](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-deviceguard).

### 4.3 Memory Integrity (HVCI)

Memory Integrity is a VBS security feature. It is also known as Hypervisor-Protected Code Integrity (HVCI) or Hypervisor-Enforced Code Integrity. It uses the hypervisor-backed isolated environment to help protect Windows kernel-mode code integrity.

It can be controlled through the Windows Security interface:

```text
Windows Security
  > Device security
    > Core isolation details
      > Memory integrity
```

The initial diagnostic showed:

```text
SecurityServicesConfigured : {2}
SecurityServicesRunning    : {2}
```

This indicated that Memory Integrity was configured and running.

Microsoft explains the relationship between VBS, the hypervisor, and Memory Integrity in [Enable virtualization-based protection of code integrity](https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity).

**Security warning:** Turning off Memory Integrity reduces protection against some kernel-level attacks. It should not be disabled casually or left off without considering the security trade-off.

## 5. Investigation: how the cause was narrowed down

The investigation was performed in stages rather than randomly disabling Windows features.

### Stage 1 — Confirm the hypervisor was running

Command:

```powershell
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
```

Result:

```text
True
```

This confirmed that Windows had actually launched its hypervisor. The BCD configuration was also set to `hypervisorlaunchtype Auto`.

### Stage 2 — Inspect VBS and Memory Integrity

Command:

```powershell
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard `
  -ClassName Win32_DeviceGuard |
  Format-List VirtualizationBasedSecurityStatus,
              SecurityServicesConfigured,
              SecurityServicesRunning
```

Initial result:

```text
VirtualizationBasedSecurityStatus : 2
SecurityServicesConfigured        : {2}
SecurityServicesRunning           : {2}
```

This showed that VBS and Memory Integrity were active.

### Stage 3 — Turn off Memory Integrity as a controlled test

Memory Integrity was switched off using:

```text
Windows Security
  > Device security
    > Core isolation details
      > Memory integrity: Off
```

Windows was restarted, and the same checks were repeated.

The post-restart result showed:

```text
HypervisorPresent                  : True
VirtualizationBasedSecurityStatus  : 2
SecurityServicesConfigured         : {0}
SecurityServicesRunning            : {0}
```

The registry value for Memory Integrity also showed:

```text
Enabled : 0
```

However, `powercfg /a` still reported:

```text
Hibernate
    An internal system component has disabled hibernation.
        Hypervisor
```

**Finding:** Disabling Memory Integrity alone did not solve the problem. The hypervisor was still running, and VBS was still reported as enabled and running. This ruled out Memory Integrity alone as the explanation for the Hibernate restriction.

### Stage 4 — Disable VBS through Group Policy

The Local Group Policy setting **Turn On Virtualization Based Security** was changed to **Disabled** under `Computer Configuration > Administrative Templates > System > Device Guard`.

The machine was restarted after applying the policy.

This was part of the final working configuration. The investigation did not establish that changing this policy alone was sufficient; the hypervisor boot setting was also changed.

### Stage 5 — Prevent the hypervisor from launching

An elevated terminal was opened, and the following command was run:

```powershell
bcdedit /set hypervisorlaunchtype off
```

Windows was restarted so that the boot configuration change could take effect.

After the hypervisor was prevented from launching, hibernation was enabled again using `powercfg /h on`. Hibernate and Fast Startup then appeared in the power settings on the test machine.

**Finding:** The successful combination disabled Memory Integrity, disabled VBS through Group Policy, and set the hypervisor launch type to `Off`. The strongest direct evidence is that Windows had explicitly named the active hypervisor as the Hibernate blocker, and disabling hypervisor launch was the decisive boot-level change.

## 6. Working configuration: enable Hibernate and Fast Startup

> **Warning — read before continuing:** This configuration turns off virtualization-based security and prevents the Windows hypervisor from launching. WSL 2 and Docker Desktop's WSL 2 backend will not run in this mode. Your security posture is also reduced while VBS and Memory Integrity are disabled. Do not apply this to a work-managed device without permission from the administrator.

### Before making changes

1. Save your work and make sure you can restart the PC safely.
2. If BitLocker or Device Encryption is enabled, make sure you can access the recovery key before making boot-configuration changes. Do not disable Secure Boot or BitLocker as a routine part of this procedure.
3. Open Windows Terminal or PowerShell as **Administrator** for the command-line steps.
4. Record the current settings so that you can restore them later if needed.

### Step 1 — Turn off Memory Integrity in Windows Security

1. Open **Windows Security**.
2. Select **Device security**.
3. Under **Core isolation**, select **Core isolation details**.
4. Find **Memory integrity** and switch it **Off**.
5. Do not restart yet if you are also applying the VBS policy and hypervisor setting below; complete the other settings and then restart once.

### Step 2 — Disable VBS using Local Group Policy

This step applies to Windows editions that include Local Group Policy Editor, such as Windows 11 Pro.

1. Press `Win + R`.
2. Enter `gpedit.msc` and press Enter.
3. Navigate to:

   ```text
   Computer Configuration
     > Administrative Templates
       > System
         > Device Guard
   ```

4. Open **Turn On Virtualization Based Security**.
5. Select **Disabled**.
6. Select **Apply**, then **OK**.

If the PC is managed by an organization, domain or device-management policy may override local settings. Do not attempt to bypass an organization-managed policy.

### Step 3 — Disable hypervisor launch

Open **PowerShell or Windows Terminal as Administrator**, then run:

```powershell
bcdedit /set hypervisorlaunchtype off
```

Expected result:

```text
The operation completed successfully.
```

This changes the boot configuration. Restart Windows before expecting the change to take effect.

### Step 4 — Restart Windows

Restart the PC normally. Do not just sign out or close the lid.

### Step 5 — Enable the hibernation file

After the restart, open an elevated PowerShell or Command Prompt and run:

```powershell
powercfg /h on
```

For full Hibernate support, set the hibernation file type to `full`:

```powershell
powercfg /h /type full
```

Optional: if you need to explicitly set the hibernation file size, the test machine used 40% of physical memory:

```powershell
powercfg /h /size 40
```

A full hibernation file supports Hibernate, Hybrid Sleep (if the platform supports the required S1-S3 sleep state), and Fast Startup. Microsoft's documented default full-file size is 40% of physical memory. A reduced hibernation file is intended for Fast Startup and does not support full Hibernate. See [Microsoft: System power states](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states).

### Step 6 — Verify Hibernate and Fast Startup

Run:

```powershell
powercfg /a
```

Confirm that **Hibernate** appears under the available sleep states.

Then open:

```text
Control Panel
  > Hardware and Sound
    > Power Options
      > Choose what the power buttons do
        > Change settings that are currently unavailable
```

The Hibernate and Fast Startup choices should be available if Windows supports them in the current configuration.

If you want Hibernate to appear in the Start menu, use the same Power Options page and enable the **Hibernate** checkbox under Shutdown settings.

## 7. Verify the result

Use the following diagnostic block after restarting and enabling hibernation:

```powershell
Write-Host "`n=== HYPERVISOR STATUS ==="
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent

Write-Host "`n=== VBS AND MEMORY INTEGRITY ==="
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard `
  -ClassName Win32_DeviceGuard |
  Format-List VirtualizationBasedSecurityStatus,
              SecurityServicesConfigured,
              SecurityServicesRunning

Write-Host "`n=== HYPERVISOR BOOT CONFIGURATION ==="
bcdedit /enum '{current}' | Select-String -Pattern 'hypervisorlaunchtype'

Write-Host "`n=== HIBERNATION STATUS ==="
powercfg /a

Write-Host "`n=== HIBERNATION FILE ==="
Get-Item C:\hiberfil.sys -Force -ErrorAction SilentlyContinue |
  Select-Object FullName, Length, Attributes
```

The expected indicators for the Hibernate-oriented configuration are:

- `HypervisorPresent` is `False` because the hypervisor was not launched.
- `hypervisorlaunchtype` is `Off`.
- `powercfg /a` lists Hibernate as available.
- `C:\hiberfil.sys` exists after hibernation has been enabled.

VBS and Memory Integrity status should be checked independently; do not infer their state only from the fact that the hypervisor is off.

## 8. Trade-offs and how to restore WSL 2 / Docker

The Hibernate-oriented configuration is not suitable when you need WSL 2 or Docker Desktop's WSL 2 backend running. Microsoft documents that WSL 2 depends on the Virtual Machine Platform and the Windows hypervisor. Microsoft troubleshooting guidance specifically says that `hypervisorlaunchtype Off` means the hypervisor is disabled and recommends `Auto` when WSL 2 needs it.

### Switch back to virtualization mode

To allow the hypervisor to launch again:

1. Open an elevated PowerShell or Windows Terminal.
2. Run:

   ```powershell
   bcdedit /set hypervisorlaunchtype auto
   ```

3. In Local Group Policy Editor, return **Turn On Virtualization Based Security** to the appropriate state for your device. For a personal unmanaged device where you want the Windows default behavior, this may be **Not Configured**; in a managed environment, follow the organization's policy.
4. If you want Memory Integrity, turn it back **On** in Windows Security under **Device security > Core isolation details**.
5. Restart Windows.
6. Verify the hypervisor and WSL:

   ```powershell
   (Get-CimInstance Win32_ComputerSystem).HypervisorPresent
   wsl -l -v
   ```

7. Start your Linux distribution and Docker Desktop to confirm that they work.

With `hypervisorlaunchtype Auto`, the hypervisor can launch again. On the tested machine, that returned the system to the configuration where `powercfg /a` reported Hibernate blocked by Hypervisor. Your own result may vary with Windows build, firmware, security policy, and enabled virtualization features.

### Two operating modes

| Mode | Hypervisor boot setting | VBS / Memory Integrity | Hibernate | WSL 2 / Docker Desktop WSL 2 |
|---|---|---|---|---|
| Hibernate-focused | `Off` | Disabled for the tested configuration | Available in the reported test | Not available |
| Virtualization-focused | `Auto` | Can be enabled according to security policy | Blocked on the reported test configuration | Available |

This is a practical trade-off for the tested machine, not a claim that every Windows 11 system has the same limitation.

## 9. Troubleshooting notes

### The full Hyper-V role is disabled, but `HypervisorPresent` is still `True`

This is possible. WSL 2 uses the Virtual Machine Platform and the Windows hypervisor architecture; it does not require the full Hyper-V management role to be installed. VBS also uses the hypervisor. Therefore, seeing the Hyper-V role unchecked in Windows Features does not prove that the hypervisor is not running.

### Memory Integrity is Off, but Hibernate is still blocked

That happened during this investigation. After Memory Integrity was disabled and the PC restarted, the hypervisor remained active and VBS still reported as running. `powercfg /a` continued to name Hypervisor. Disabling Memory Integrity alone was therefore not sufficient in this configuration.

### VBS Group Policy says Disabled, but the hypervisor still runs

The policy and the hypervisor boot configuration are different controls. A running hypervisor can remain active for other enabled virtualization requirements. Check the actual runtime state with:

```powershell
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
```

Also inspect the boot setting with:

```powershell
bcdedit /enum '{current}'
```

### `powercfg /h on` succeeds, but Hibernate is still unavailable

Enabling the hibernation file does not override an active hypervisor restriction. Check `powercfg /a` and address the component named by the output. Do not assume that the presence of `hiberfil.sys` means Hibernate is available.

### Fast Startup is unavailable

Fast Startup depends on hibernation support and the appropriate hibernation file configuration. First make sure `powercfg /a` reports Hibernate as available (for a full hibernation file). Then check the Fast Startup option in Power Options. Avoid changing `HiberbootEnabled` in the registry as a substitute for fixing the underlying hibernation restriction.

### Hybrid Sleep remains unavailable

The test platform exposed Modern Standby (`S0 Low Power Idle`) and did not support S3. Hybrid Sleep requires an S1-S3 sleep state, so this can remain unavailable even after Hibernate is fixed. This is a platform/firmware sleep-state limitation, separate from the hypervisor's Hibernate block.

### Do not disable unrelated security or firmware protections blindly

This procedure does not require turning off Secure Boot, TPM, Microsoft Defender, or the full Windows Hyper-V role. Do not change these as speculative troubleshooting steps.

## 10. Summary

The original error was:

```text
Hibernate
    An internal system component has disabled hibernation.
        Hypervisor
```

The investigation found that the system hypervisor was running, VBS was enabled, and Memory Integrity was active. Turning off Memory Integrity alone did not restore Hibernate. The working configuration reported by the test was:

1. Turn **Memory Integrity Off** in Windows Security.
2. Set **Turn On Virtualization Based Security** to **Disabled** in Local Group Policy.
3. Run `bcdedit /set hypervisorlaunchtype off` from an elevated terminal and restart.
4. Run `powercfg /h on` and set the hibernation file type to `full`.
5. Verify with `powercfg /a` and the Power Options UI.

The most important trade-off is that disabling hypervisor launch makes WSL 2 and Docker Desktop's WSL 2 backend unavailable until the hypervisor is restored with `bcdedit /set hypervisorlaunchtype auto` and Windows is restarted.

**Bottom line:** On this particular Windows 11 laptop configuration, disabling the hypervisor at boot removed the Hibernate blocker. VBS and Memory Integrity were also disabled as part of the successful configuration, but Memory Integrity alone was tested and was not sufficient to resolve the problem.

## References

- Microsoft Learn — [BCDEdit /set](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit--set)
- Microsoft Learn — [Troubleshooting Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/troubleshooting)
- Microsoft Learn — [Manual installation steps for older versions of WSL](https://learn.microsoft.com/en-us/windows/wsl/install-manual)
- Microsoft Learn — [Enable virtualization-based protection of code integrity (Memory Integrity)](https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity)
- Microsoft Learn — [DeviceGuard Policy CSP](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-deviceguard)
- Microsoft Learn — [System power states](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states)
- GitHub Docs — [Adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)

---

*This article describes a real troubleshooting sequence on one anonymized Windows 11 system. Windows build, firmware, hardware, security policy, and installed virtualization products can change the result. Back up important data, understand the security implications, and verify each change on your own device.*
