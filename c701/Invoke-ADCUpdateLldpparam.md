# Invoke-ADCUpdateLldpparam

## SYNOPSIS
Update LLDP configuration Object.

## SYNTAX

```
Invoke-ADCUpdateLldpparam [[-Holdtimetxmult] <Double>] [[-Timer] <Double>] [[-Mode] <String>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for lldp params resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateLldpparam
```

An example how to update lldpparam configuration Object(s).

## PARAMETERS

### -Holdtimetxmult
A multiplier for calculating the duration for which the receiving device stores the LLDP information in its database before discarding or removing it.
The duration is calculated as the holdtimeTxMult (Holdtime Multiplier) parameter value multiplied by the timer (Timer) parameter value.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Timer
Interval, in seconds, between LLDP packet data units (LLDPDUs).
that the Citrix ADC sends to a directly connected device.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Mode
Global mode of Link Layer Discovery Protocol (LLDP) on the Citrix ADC.
The resultant LLDP mode of an interface depends on the LLDP mode configured at the global and the interface levels. 
Possible values = NONE, TRANSMITTER, RECEIVER, TRANSCEIVER

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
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

## NOTES
File Name : Invoke-ADCUpdateLldpparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lldp/lldpparam/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

