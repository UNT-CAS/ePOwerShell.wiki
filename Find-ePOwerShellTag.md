## Alias

`Find-ePOTag`

## Available Parameters

* Tag

## Process

1. Queries your ePO Server for a tag
    * If no tag is specified, searches for all tags
2. Populates an array with tags that match the required criteria
3. Returns the array of matching tag with:
    * Tag Name
    * Tag ID
    * Tag Description

## Examples

### Example 1 - Find group based off of it's name

```powershell
PS> Find-ePOwerShellTag 'Tag1'
```

### Example 2 - Find all groups

```powershell
PS> Find-ePOwerShellTag
```