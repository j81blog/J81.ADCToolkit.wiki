# Invoke-ADCGetSpilloverpolicyStats

## SYNOPSIS
Get Spillover statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSpilloverpolicyStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetSpilloverpolicyStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for Spillover policy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSpilloverpolicyStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSpilloverpolicyStats -GetAll
```

Get all spilloverpolicy data.

### EXAMPLE 3
```
Invoke-ADCGetSpilloverpolicyStats -name <string>
```

Get spilloverpolicy object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetSpilloverpolicyStats -Filter @{ 'name'='<value>' }
```

Get spilloverpolicy data with a filter.

## PARAMETERS

### -Name
Name of the spillover policy for which to show detailed statistics.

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
Retrieve all spilloverpolicy object(s).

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
File Name : Invoke-ADCGetSpilloverpolicyStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/spillover/spilloverpolicy/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

