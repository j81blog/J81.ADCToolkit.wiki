# Invoke-ADCGetIp6tunnelparam

## SYNOPSIS
Get Network configuration object(s).

## SYNTAX

```
Invoke-ADCGetIp6tunnelparam [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

## DESCRIPTION
Configuration for ip6 tunnel parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetIp6tunnelparam
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetIp6tunnelparam -GetAll
```

Get all ip6tunnelparam data.

### EXAMPLE 3
```
Invoke-ADCGetIp6tunnelparam -name <string>
```

Get ip6tunnelparam object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetIp6tunnelparam -Filter @{ 'name'='<value>' }
```

Get ip6tunnelparam data with a filter.

## PARAMETERS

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
Retrieve all ip6tunnelparam object(s).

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
File Name : Invoke-ADCGetIp6tunnelparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/ip6tunnelparam/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

