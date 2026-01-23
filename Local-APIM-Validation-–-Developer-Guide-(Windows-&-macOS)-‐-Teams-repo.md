
# 🧪 Local APIM Validation – Developer Guide (Windows & macOS)

This page explains how to run the APIM validation scripts locally.  
These scripts replicate the exact same checks that run in GitHub Actions:

- **APIM Structure Validator**
- **APIM Policy Rules Validator**
- **Combined Local Validator** (recommended)
- **Carbon Metrics Evaluation**

Running these locally ensures your changes pass validation **before** creating a pull request.

---

## 📌 1. Install PowerShell 7+ (`pwsh`)

PowerShell 7 works on both **Windows** and **macOS** and matches the environment used in CI.

---

### **Windows Installation**

Install from Microsoft Store:

1. Open **Microsoft Store**
2. Search for **PowerShell**
3. Install **PowerShell 7** (blue icon)

Or download from GitHub Releases:  
https://github.com/PowerShell/PowerShell

Verify installation:

```powershell
pwsh --version
```

---

### **macOS Installation**

Requires Homebrew:

```bash
brew install --cask powershell
```

Verify:

```bash
pwsh --version
```

---

## 📌 2. Allow Script Execution (Windows & macOS)

If you see:

> “running scripts is disabled…”

Run this inside pwsh:

```pwsh
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
```

This only applies to the **current terminal session**.

---

## 📌 3. Running the APIM Structure Validator

Run this from the **root of the repository**:

```pwsh
pwsh ./scripts/Validate-APIMStructure.ps1 `
    -Journey both `
    -Environment base `
    -FailOnError `
    -EnforceUpperSnakeCaseDisplayName
```

(macOS users may use `\` instead of backticks.)

---

## 📌 4. Running the APIM Policy Rules Validator

```pwsh
pwsh ./scripts/Validate-APIMPolicyRules.ps1 `
    -RootPath . `
    -Journey both `
    -Environments base,dev,pre,tst `
    -ApiName "*" `
    -FailOnError `
    -SuppressQuoteLint
```

---

## 📌 5. Combined Validation (Recommended)

If your repo includes a combined local runner (`Validate-Local.ps1`):

```pwsh
pwsh ./scripts/Validate-Local.ps1
```

### Optional parameters

| Purpose | Command |
|--------|---------|
| Structure only | `pwsh ./scripts/Validate-Local.ps1 -Mode structure` |
| Policies only | `pwsh ./scripts/Validate-Local.ps1 -Mode policies` |
| Offline carbon metrics | `pwsh ./scripts/Validate-Local.ps1 -OfflineCarbon` |
| Open generated report | `pwsh ./scripts/Validate-Local.ps1 -OpenReport` |

The combined validator generates a full detailed report:

```
.local/validation-summary.md
```

---

## 📌 6. One‑click VS Code Task (Optional)

Create:

```
.vscode/tasks.json
```

Add:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Run Local APIM Validation",
      "type": "shell",
      "command": "pwsh",
      "args": [
        "-File",
        "${workspaceFolder}/scripts/Validate-Local.ps1",
        "-OpenReport"
      ],
      "problemMatcher": []
    }
  ]
}
```

Run via:

**Terminal → Run Task → Run Local APIM Validation**

---

## 📌 7. Troubleshooting

### ❗ `pwsh: command not found`
- Install **PowerShell 7+**
- Restart VS Code or terminal

### ❗ “Script cannot be loaded” (execution policy)
Run:

```pwsh
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
```

### ❗ macOS: Permission denied
```bash
chmod +x ./scripts/*.ps1
```

### ❗ Validation works in GitHub Actions but fails locally
Try:

```pwsh
pwsh ./scripts/Validate-Local.ps1 -OpenReport
```

This produces a full diagnostic report.

---

## 📌 8. FAQ

### Do I need PowerShell 7?
**Yes** — required for cross‑platform compatibility and alignment with GitHub Actions.

### Can I run validators separately?
Yes:

Structure:

```pwsh
pwsh ./scripts/Validate-APIMStructure.ps1
```

Policies:

```pwsh
pwsh ./scripts/Validate-APIMPolicyRules.ps1
```

Combined:

```pwsh
pwsh ./scripts/Validate-Local.ps1
```

### Where is the local validation report saved?
```
.local/validation-summary.md
```

---

## 📌 9. Summary

| Feature | Windows | macOS |
|--------|---------|--------|
| Structure Validation | ✔ | ✔ |
| Policies Validation | ✔ | ✔ |
| Carbon Metrics | ✔ | ✔ |
| Combined Local Validator | ✔ | ✔ |
| VS Code Task | ✔ | ✔ |

---
