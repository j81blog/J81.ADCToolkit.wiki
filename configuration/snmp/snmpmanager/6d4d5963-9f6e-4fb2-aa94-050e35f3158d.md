# Invoke-ADCGetSnmpmanager

## SYNOPSIS
Get SNMP configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSnmpmanager [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetSnmpmanager [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for manager resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSnmpmanager
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSnmpmanager -GetAll
```

Get all snmpmanager data.

### EXAMPLE 3
```
Invoke-ADCGetSnmpmanager -Count
```

Get the number of snmpmanager objects.

### EXAMPLE 4
```
Invoke-ADCGetSnmpmanager -name <string>
```

Get snmpmanager object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetSnmpmanager -Filter @{ 'name'='<value>' }
```

Get snmpmanager data with a filter.

## PARAMETERS

### -Count
If specified, the count of the snmpmanager object(s) will be returned.

```yaml
Type: SwitchParameter
Parameter Sets: Count
Aliases:

Required: True
Position: Named
Default value: False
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
Retrieve all snmpmanager object(s).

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

### -ViewSummary
When specified, only a summary of information is returned.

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
File Name : Invoke-ADCGetSnmpmanager
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/snmp/snmpmanager/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

