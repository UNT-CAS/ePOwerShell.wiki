## Alias

`Get-ePOCoreHelp`

## Available Parameters

* Command

## Process

1. Queries your ePO Server for the API help page
    * If a command is specified, only queries the one command
2. Formats the returned list of commands into three sections:
    1. Command
    2. Parameters
    3. Description
3. Returns the array of commands

## Examples

### Example 1 - Get a specific command

```powershell
PS> Get-ePOwerShellCoreHelp 'system.find'
```

### Example 2 - Get all commands

```powershell
PS> Get-ePOwerShellCoreHelp
```