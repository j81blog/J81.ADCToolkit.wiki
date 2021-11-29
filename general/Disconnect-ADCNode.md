# Disconnect-ADCNode

## SYNOPSIS
Disconnect a session with Citrix ADC.

## SYNTAX

```
Disconnect-ADCNode [[-ADCSession] <Object>] [-PassThru] [<CommonParameters>]
```

## DESCRIPTION
Disconnect a session with Citrix ADC.

## EXAMPLES

### EXAMPLE 1
```
Disconnect-ADCNode
```

Disconnect the (current active) ADC Node

## PARAMETERS

### -ADCSession
The Session variable

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: (Get-ADCSession)
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
{{ Fill PassThru Description }}

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Disconnect-ADCNode
Version   : v2111.2607
Author    : John Billekens
Requires  : PowerShell v5.1 and up
            ADC 11.x and up

## RELATED LINKS
