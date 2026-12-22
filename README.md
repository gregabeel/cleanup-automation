# Cleanup Automation

A PowerShell script demonstrating `SupportsShouldProcess` with batch processing, quarantine capability, and admin notifications.

## Features

- **SupportsShouldProcess**: Support `-WhatIf` and `-Confirm` parameters
- **Batch Processing**: Confirm in batches instead of per-file (ConfirmImpact: Low)
- **Quarantine Mode**: Move files to safe quarantine instead of permanent deletion
- **Admin Notifications**: Track and report cleanup operations
- **Structured Logging**: CSV reports and detailed logs

## Usage

```powershell
# Preview what would be cleaned
.\cleanup.ps1 -TargetPath "C:\Logs" -DaysOld 30 -WhatIf -Verbose

# Move to quarantine instead of delete
.\cleanup.ps1 -TargetPath "C:\Logs" -QuarantinePath "C:\Quarantine" -Verbose

# Full automation with notifications
.\cleanup.ps1 -TargetPath "C:\Logs" -QuarantinePath "C:\Quarantine" `
  -LogPath "C:\Logs\cleanup.log" -NotifyAdmins "admin@company.com"
