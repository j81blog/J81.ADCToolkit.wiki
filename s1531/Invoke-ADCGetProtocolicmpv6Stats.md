# Invoke-ADCGetProtocolicmpv6Stats

## SYNOPSIS
Get Protocol statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetProtocolicmpv6Stats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetProtocolicmpv6Stats [-Clearstats <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for icmpv6 resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetProtocolicmpv6Stats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetProtocolicmpv6Stats -GetAll
```

Get all protocolicmpv6 data.

### EXAMPLE 3
```
Invoke-ADCGetProtocolicmpv6Stats -name <string>
```

Get protocolicmpv6 object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetProtocolicmpv6Stats -Filter @{ 'name'='<value>' }
```

Get protocolicmpv6 data with a filter.

## PARAMETERS

### -Clearstats
Clear the statsistics / counters. 
Possible values = basic, full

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
Retrieve all protocolicmpv6 object(s).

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
File Name : Invoke-ADCGetProtocolicmpv6Stats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/protocol/protocolicmpv6/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

