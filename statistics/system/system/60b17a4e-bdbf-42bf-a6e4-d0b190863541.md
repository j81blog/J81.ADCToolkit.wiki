# Invoke-ADCGetSystemStats

## SYNOPSIS
Get System statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSystemStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetSystemStats [-Clearstats <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for system.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSystemStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSystemStats -GetAll
```

Get all system data.

### EXAMPLE 3
```
Invoke-ADCGetSystemStats -name <string>
```

Get system object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetSystemStats -Filter @{ 'name'='<value>' }
```

Get system data with a filter.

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
Retrieve all system object(s).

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
File Name : Invoke-ADCGetSystemStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/system/system/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

