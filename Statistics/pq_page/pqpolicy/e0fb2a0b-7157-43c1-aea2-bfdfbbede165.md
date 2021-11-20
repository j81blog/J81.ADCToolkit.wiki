---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCGetPqpolicyStats

## SYNOPSIS
Get Priority Queuing statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetPqpolicyStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetPqpolicyStats [-Policyname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for PQ policy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetPqpolicyStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetPqpolicyStats -GetAll
```

Get all pqpolicy data.

### EXAMPLE 3
```
Invoke-ADCGetPqpolicyStats -name <string>
```

Get pqpolicy object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetPqpolicyStats -Filter @{ 'name'='<value>' }
```

Get pqpolicy data with a filter.

## PARAMETERS

### -Policyname
Name of the priority queuing policy whose statistics must be displayed.
If a name is not provided, statistics of all priority queuing policies are shown.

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
Retrieve all pqpolicy object(s).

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
File Name : Invoke-ADCGetPqpolicyStats
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/pq/pqpolicy.md/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

