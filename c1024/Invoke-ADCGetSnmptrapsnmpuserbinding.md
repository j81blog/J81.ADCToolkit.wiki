# Invoke-ADCGetSnmptrapsnmpuserbinding

## SYNOPSIS
Get SNMP configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSnmptrapsnmpuserbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetSnmptrapsnmpuserbinding [-Trapdestination <String>] [-Version <String>] [-Td <Double>]
 [-Trapclass <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the snmpuser that can be bound to snmptrap.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSnmptrapsnmpuserbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSnmptrapsnmpuserbinding -GetAll
```

Get all snmptrap_snmpuser_binding data.

### EXAMPLE 3
```
Invoke-ADCGetSnmptrapsnmpuserbinding -Count
```

Get the number of snmptrap_snmpuser_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetSnmptrapsnmpuserbinding -name <string>
```

Get snmptrap_snmpuser_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetSnmptrapsnmpuserbinding -Filter @{ 'name'='<value>' }
```

Get snmptrap_snmpuser_binding data with a filter.

## PARAMETERS

### -Trapdestination
IPv4 or the IPv6 address of the trap listener to which the Citrix ADC is to send SNMP trap messages.

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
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
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Td
Integer value that uniquely identifies the traffic domain in which you want to configure the entity.
If you do not specify an ID, the entity becomes part of the default traffic domain, which has an ID of 0.

```yaml
Type: Double
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Trapclass
Type of trap messages that the Citrix ADC sends to the trap listener: Generic or the enterprise-specific messages defined in the MIB file. 
Possible values = generic, specific

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Filter
Specify a filter.
-Filter @{ 'name'='\<value\>' }

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: @{ }
Accept pipeline input: False
Accept wildcard characters: False
```

### -GetAll
Retrieve all snmptrap_snmpuser_binding object(s).

```yaml
Type: SwitchParameter
Parameter Sets: GetAll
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
File Name : Invoke-ADCGetSnmptrapsnmpuserbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/snmp/snmptrap_snmpuser_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

