# Invoke-ADCGetLsnnat64Stats

## SYNOPSIS
Get Lsn statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLsnnat64Stats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetLsnnat64Stats [-Clearstats <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Read/write properties

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLsnnat64Stats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLsnnat64Stats -GetAll
```

Get all lsnnat64 data.

### EXAMPLE 3
```
Invoke-ADCGetLsnnat64Stats -name <string>
```

Get lsnnat64 object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetLsnnat64Stats -Filter @{ 'name'='<value>' }
```

Get lsnnat64 data with a filter.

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
Retrieve all lsnnat64 object(s).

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
File Name : Invoke-ADCGetLsnnat64Stats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/lsn/lsnnat64/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

