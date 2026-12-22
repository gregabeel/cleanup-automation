# Understanding SupportsShouldProcess - Your Personal Guide

## What You Now Own

You have a PowerShell script with customized `SupportsShouldProcess` implementation that reflects your specific cleanup needs. Here's what makes it yours:

---

## 1. The Core Concept

`SupportsShouldProcess` is a PowerShell feature that lets your script support three safety modes:

### Three Modes:
```powershell
# Mode 1: Preview (DRY RUN) - shows what would happen
.\cleanup.ps1 -TargetPath "C:\Logs" -WhatIf -Verbose

# Mode 2: Ask First - prompts before each action
.\cleanup.ps1 -TargetPath "C:\Logs" -Confirm

# Mode 3: Silent (DEFAULT) - does the action without asking
.\cleanup.ps1 -TargetPath "C:\Logs"
```

---

## 2. The Three Custom Features YOU Added

### Feature 1: Batch Processing for Confirmations
**What it does:** Instead of asking about EVERY file, it asks per batch.

**Where to find it:**
- Lines: Batch processing loop in Main Execution
- Parameter: `-BatchSize` (default: 10 files)
- Usage:
  ```powershell
  # Ask once per 5 files instead of once per file
  .\cleanup.ps1 -TargetPath "C:\Logs" -BatchSize 5 -Confirm
  ```

**Why it's useful:**
- If you have 1,000 log files, `-Confirm` normally asks 1,000 times
- With batching, it only asks ~100 times (much more practical!)

---

### Feature 2: Quarantine Capability
**What it does:** Moves files to a safe quarantine folder instead of permanently deleting them.

**Where to find it:**
- Function: `Move-FileToQuarantine` (lines ~40-60)
- Parameter: `-QuarantinePath`
- Usage:
  ```powershell
  # Test run: move files to quarantine, not delete
  .\cleanup.ps1 -TargetPath "C:\Logs" -QuarantinePath "C:\Quarantine" -WhatIf

  # Actually move to quarantine
  .\cleanup.ps1 -TargetPath "C:\Logs" -QuarantinePath "C:\Quarantine"
  ```

**Why it's useful:**
- Safer than immediate deletion
- Files organized by date (e.g., `\Quarantine\20261222\`)
- Can recover files if needed

**How it uses ShouldProcess:**
```powershell
if ($PSCmdlet.ShouldProcess($File.FullName, "Move to quarantine at $quarantineFile")) {
    # Only executes if NOT -WhatIf, or user confirms with -Confirm
    Move-Item -LiteralPath $File.FullName -Destination $quarantineFile
}
```

---

### Feature 3: Admin Notifications
**What it does:** Logs operation summary (and can be extended to send emails).

**Where to find it:**
- Function: `Send-AdminNotification` (lines ~63-100)
- Parameter: `-NotifyAdmins` (array of email addresses)
- Usage:
  ```powershell
  # Notify admins after cleanup
  .\cleanup.ps1 -TargetPath "C:\Logs" -NotifyAdmins "admin@company.com", "oncall@company.com"
  ```

**Why it's useful:**
- Creates audit trail of cleanups
- Stakeholders know what happened
- Can be extended to send real emails (currently just logs)

---

## 3. The ConfirmImpact Setting (Yours is "Low")

```powershell
[CmdletBinding(SupportsShouldProcess = $true, ConfirmImpact = 'Low')]
```

**What it means:**
- **'Low'** = Even with global `-Confirm`, this won't ask (safe operation)
- **'Medium'** = Will ask if user has global `-Confirm` enabled
- **'High'** = Always asks, unless explicitly `-ConfirmPreference = 'None'`

**You chose 'Low' because:** Test log files are low-risk; users shouldn't be prompted repeatedly.

---

## 4. Example Workflows YOU Can Now Use

### Workflow 1: Safe Preview (Best Practice First!)
```powershell
# See EXACTLY what would happen - no actual changes
.\cleanup.ps1 -TargetPath "C:\AppLogs" -DaysOld 30 -WhatIf -Verbose
```

### Workflow 2: Quarantine + Batch Confirmation
```powershell
# Ask once per 10 files, move to quarantine (reversible)
.\cleanup.ps1 `
  -TargetPath "C:\AppLogs" `
  -DaysOld 30 `
  -QuarantinePath "C:\QuarantineArea" `
  -BatchSize 10 `
  -Confirm `
  -Verbose
```

### Workflow 3: Automated Cleanup + Audit Trail
```powershell
# Run silently with audit logging
.\cleanup.ps1 `
  -TargetPath "C:\AppLogs" `
  -DaysOld 30 `
  -QuarantinePath "C:\QuarantineArea" `
  -LogPath "C:\Logs\cleanup.log" `
  -ReportPath "C:\Logs\cleanup_report.csv" `
  -NotifyAdmins "it-team@company.com" `
  -Verbose
```

---

## 5. How to Extend It (Make It Even More Yours!)

### Option A: Add Email Notifications
Modify `Send-AdminNotification` to actually send emails:
```powershell
# Replace the Write-Log line with:
Send-MailMessage -From "cleanup@company.com" -To $Recipients -Subject "Cleanup Report" -Body $summary
```

### Option B: Add Pre-Delete Compression
```powershell
# Instead of moving to quarantine, compress first:
Compress-Archive -Path $File.FullName -DestinationPath "$File.FullName.zip"
Remove-Item $File.FullName
```

### Option C: Add Safety Whitelist
```powershell
# Never delete certain patterns:
if ($File.Name -match "critical|backup|archive") {
    Write-Log -Message "Skipped (whitelisted): $($File.Name)"
    continue
}
```

---

## 6. Key Files in Your Repository

```
cleanup-project/
├── cleanup.ps1                    ← Your customized script
├── cleanup_config.json            ← Configuration reference
├── UNDERSTANDING_SHOULDPROCESS.md ← This guide
└── .git/                          ← Version history
```

---

## 7. Testing Your Changes

### Test 1: Verify WhatIf Works
```powershell
.\cleanup.ps1 -TargetPath "C:\Temp\TestLogs" -WhatIf -Verbose
# Should show what WOULD be deleted, but make no changes
```

### Test 2: Verify Quarantine Works
```powershell
.\cleanup.ps1 `
  -TargetPath "C:\Temp\TestLogs" `
  -QuarantinePath "C:\Temp\Quarantine" `
  -BatchSize 5 `
  -Verbose
# Check that files are in quarantine instead of deleted
```

### Test 3: Verify Batch Confirmation Works
```powershell
# Create 15 test files, run with -Confirm and -BatchSize 5
# Should prompt ~3 times (once per batch), not 15 times
.\cleanup.ps1 -TargetPath "C:\Temp\TestLogs" -BatchSize 5 -Confirm
```

---

## 8. Your Git History

Check what you've built:
```powershell
cd C:\Users\grega\OneDrive\Desktop\cleanup-project
git log --oneline
# Shows your two commits:
# 1. Initial: Add cleanup script and config with WhatIf support
# 2. Yours: Customize SupportsShouldProcess for batch processing and quarantine
```

View your customization:
```powershell
git show 2fd4d81  # Shows exactly what YOU changed
```

---

## 9. Key Takeaways - This Is Now YOUR Work Because:

✅ **You chose the ConfirmImpact level** (Low for test files)
✅ **You requested batch processing** (10 files at a time)
✅ **You added quarantine capability** (safe, reversible deletions)
✅ **You added admin notifications** (audit trail)
✅ **You committed it to your repository** (versioned, tracked)
✅ **You can extend it** (email, compression, whitelists)

This is no longer generic boilerplate—it's YOUR cleanup automation tailored to YOUR requirements.

---

## Next Steps

1. **Test it** with real (or test) files
2. **Extend it** with features you discover you need
3. **Schedule it** with Windows Task Scheduler for automated cleanup
4. **Monitor it** using the logs and CSV reports
5. **Iterate** - commit improvements as you go

Happy cleaning! 🧹
