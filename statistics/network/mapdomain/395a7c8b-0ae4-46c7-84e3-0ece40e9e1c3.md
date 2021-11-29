# Invoke-ADCGetMapdomainStats

## SYNOPSIS
Get Network statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetMapdomainStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetMapdomainStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for MAP-T Map Domain resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetMapdomainStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetMapdomainStats -GetAll
```

Get all mapdomain data.

### EXAMPLE 3
```
Invoke-ADCGetMapdomainStats -name <string>
```

Get mapdomain object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetMapdomainStats -Filter @{ 'name'='<value>' }
```

Get mapdomain data with a filter.

## PARAMETERS

### -Name
An integer specifying the VLAN identification number (VID).
Possible values: 1 through 4094.

```yaml
Type: String
Parameter Sets: GetByResource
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
Retrieve all mapdomain object(s).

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
File Name : Invoke-ADCGetMapdomainStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/network/mapdomain/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

