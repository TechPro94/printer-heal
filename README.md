# Printer Heal (Windows + macOS)

Clears queue/spooler, re-adds the printer, prints a test page.

## Usage

### Windows (PowerShell)
```powershell
powershell -ExecutionPolicy Bypass -File .\printer-heal.ps1 -Connection \\print01\Xerox-Floor1
```

### macOS (zsh)
```bash
chmod +x ./printer-heal.sh
./printer-heal.sh "Xerox-Floor1" "lpd://print01/Xerox-Floor1"
```

> ⚠️ Sanitized demo scripts — no real credentials or company data.
