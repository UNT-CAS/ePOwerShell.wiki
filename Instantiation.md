There are three ways to instantiate this class. All three ways assume that you've already imported `ePOwerShell.ps1`:

```powershell
. .\ePOwerShell.ps1
```

# No Arguments

The *no arguments* method assumes that you have a [settings.json](settings.json)

```powershell
$ePO = [ePO]::new()
```