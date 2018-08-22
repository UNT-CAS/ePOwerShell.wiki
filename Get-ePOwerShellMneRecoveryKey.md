## Alias

`Find-ePOMneRecoveryKey`

## Available Parameters

* LeafNodeId
    * This is the `EPOComputerProperties.ParentID`
* SerialNumber
    * Have yet to find a way of querying a computer systems Serial Number via API

## Process

1. Queries your ePO Server for a recovery key
2. If it fails to find the recovery key, throws an error
2. Returns a string containing the Recovery Key

## Examples

### Example 1 - Find recovery key of a computer

```powershell
PS> $computer = Find-ePOwerShellComputerSystem $env:ComputerName
PS> Get-ePOwerShellMneRecoveryKey $computer.'EPOComputerProperties.ParentID'
```