## Alias

`Clear-ePOTag`

## Available Parameters

* ComputerName
* TagName

## Process

1. Queries your ePO Server for a computer
2. If computer has tag applied, clears it
3. Else, if tag is not applied, then continues

## Examples

### Example 1 - Clears a single tag off one computer

```powershell
PS> Clear-ePOwerShellTag 'Computer1' 'Tag1'
```

### Example 2 - Clears a single tag off two computers

```powershell
PS> Clear-ePOwerShellTag @('Computer1', 'Computer2') 'Tag1'
```