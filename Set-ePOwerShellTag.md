## Alias

`Set-ePOTag`

## Available Parameters

* ComputerName
* TagName

## Process

1. Queries your ePO Server for a computer
2. If computer has tag applied, continues
3. Else, if tag is not applied, then applies the tag

## Examples

### Example 1 - Sets a single tag on one computer

```powershell
PS> Set-ePOwerShellTag 'Computer1' 'Tag1'
```

### Example 2 - Sets a single tag on two computers

```powershell
PS> Set-ePOwerShellTag @('Computer1', 'Computer2') 'Tag1'
```