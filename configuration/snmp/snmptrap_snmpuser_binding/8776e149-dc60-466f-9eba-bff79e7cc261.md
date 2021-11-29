# Invoke-ADCAddSnmptrapsnmpuserbinding

## SYNOPSIS
Add SNMP configuration Object.

## SYNTAX

```
Invoke-ADCAddSnmptrapsnmpuserbinding [-Trapclass] <String> [-Trapdestination] <String> [[-Td] <Double>]
 [[-Version] <String>] [-Username] <String> [[-Securitylevel] <String>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the snmpuser that can be bound to snmptrap.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddSnmptrapsnmpuserbinding -trapclass <string> -trapdestination <string> -username <string>
```

An example how to add snmptrap_snmpuser_binding configuration Object(s).

## PARAMETERS

### -Trapclass
Type of trap messages that the Citrix ADC sends to the trap listener: Generic or the enterprise-specific messages defined in the MIB file. 
Possible values = generic, specific

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Trapdestination
IPv4 or the IPv6 address of the trap listener to which the Citrix ADC is to send SNMP trap messages.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Td
Integer value that uniquely identifies the traffic domain in which you want to configure the entity.
If you do not specify an ID, the entity becomes part of the default traffic domain, which has an ID of 0.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Version
SNMP version, which determines the format of trap messages sent to the trap listener.
This setting must match the setting on the trap listener.
Otherwise, the listener drops the trap messages. 
Possible values = V1, V2, V3

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: V3
Accept pipeline input: False
Accept wildcard characters: False
```

### -Username
Name of the SNMP user that will send the SNMPv3 traps.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Securitylevel
Security level of the SNMPv3 trap. 
Possible values = noAuthNoPriv, authNoPriv, authPriv

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: AuthNoPriv
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created snmptrap_snmpuser_binding item.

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
File Name : Invoke-ADCAddSnmptrapsnmpuserbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/snmp/snmptrap_snmpuser_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

