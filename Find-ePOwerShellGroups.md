## Alias

`Find-ePOGroups`

## Available Parameters

* GroupName

## Process

1. Queries your ePO Server for a group
    * If no group is specified, searches for all groups
2. Populates an array with groups that match the required criteria
3. Returns the array of matching group

## Examples

### Example 1 - Find group based off of it's name

```powershell
PS> Find-ePOwerShellGroups 'My Support'
```

### Example 2 - Find all groups

```powershell
PS> Find-ePOwerShellGroups
```