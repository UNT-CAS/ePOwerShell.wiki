---
external help file: ePOwerShell-help.xml
Module Name: ePOwerShell
online version:
schema: 2.0.0
---

# Remove-ePOTag

## SYNOPSIS
Removes tags from computers managed in ePO

## SYNTAX

```
Remove-ePOTag [-Computer] <Object> [-TagName] <Object> [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Using the supplied ComputerName(s) and TagName(s), we can remove the tag to the computers
specified.
Tags or Computers can be passed in through the pipeline, but not both at the same time.

## EXAMPLES

### EXAMPLE 1
```
Remove-ePOTag -Computer $Computer -Tag $Tag
```

Remove a single tag on a single computer

### EXAMPLE 2
```
Remove-ePOTag -Computer @(Computer1, Computer2) -Tag Tag1
```

Remove one tag on two computers

### EXAMPLE 3
```
Remove-ePOTag Computer1 @(Tag1, Tag2)
```

Remove two tags to a single computer

## PARAMETERS

### -Computer
Specifies the name of the computer managed by ePO to have a tag applied to it.
This can be provided by:

    * An ePOComputer object
    * A computer name

This parameter can be provided through the pipeline

```yaml
Type: Object
Parameter Sets: (All)
Aliases: ComputerName, cn, Name

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -TagName
{{ Fill TagName Description }}

```yaml
Type: Object
Parameter Sets: (All)
Aliases: Tag

Required: True
Position: 2
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### None
## NOTES

## RELATED LINKS
