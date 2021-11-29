# Invoke-ADCGetPqbinding

## SYNOPSIS
Get Priority Queuing configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetPqbinding [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetPqbinding [-Vservername <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for PQ bindings resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetPqbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetPqbinding -GetAll
```

Get all pqbinding data.

### EXAMPLE 3
```
Invoke-ADCGetPqbinding -Count
```

Get the number of pqbinding objects.

### EXAMPLE 4
```
Invoke-ADCGetPqbinding -name <string>
```

Get pqbinding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetPqbinding -Filter @{ 'name'='<value>' }
```

Get pqbinding data with a filter.

## PARAMETERS

### -Vservername
Name of the load balancing virtual server for which to display the priority queuing policy.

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
Retrieve all pqbinding object(s).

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
File Name : Invoke-ADCGetPqbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/pq/pqbinding.md/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

