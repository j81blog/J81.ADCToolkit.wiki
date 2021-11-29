# Get-ADCSession

## SYNOPSIS
Verify and retrieve an active session variable

## SYNTAX

```
Get-ADCSession [[-ADCSession] <Object>] [<CommonParameters>]
```

## DESCRIPTION
Verify and retrieve an active session variable

## EXAMPLES

### EXAMPLE 1
```
Get-ADCSession
```

Get the active session and if not found, try to connect

## PARAMETERS

### -ADCSession
Specify an active session (Output from Connect-ADCNode)

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: $Script:ADCSession
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Get-ADCSession
Version   : v2111.2607
Author    : John Billekens
Requires  : PowerShell v5.1 and up
            ADC 11.x and up

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

