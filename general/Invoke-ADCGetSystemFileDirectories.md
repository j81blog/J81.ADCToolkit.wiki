# Invoke-ADCGetSystemFileDirectories

## SYNOPSIS
Return all (unique) directories within a given directory

## SYNTAX

```
Invoke-ADCGetSystemFileDirectories [-FileLocation] <String> [<CommonParameters>]
```

## DESCRIPTION
Return all (unique) directories within a given directory

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSystemFileDirectories -FileLocation "/nsconfig/ssl"
```

Get the systemfile directories

## PARAMETERS

### -FileLocation
Directory path
Example: "/nsconfig/ssl"

```yaml
Type: String
Parameter Sets: (All)
Aliases: FilePath

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCGetSystemFileDirectories
Version   : v2111.2522
Author    : John Billekens
Requires  : PowerShell v5.1 and up
            ADC 11.x and up

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

