---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCGetNslimitidentifierStats

## SYNOPSIS
Get NS statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNslimitidentifierStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetNslimitidentifierStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for limit Indetifier resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNslimitidentifierStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNslimitidentifierStats -GetAll
```

Get all nslimitidentifier data.

### EXAMPLE 3
```
Invoke-ADCGetNslimitidentifierStats -name <string>
```

Get nslimitidentifier object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetNslimitidentifierStats -Filter @{ 'name'='<value>' }
```

Get nslimitidentifier data with a filter.

## PARAMETERS

### -Name
The name of the identifier.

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
Retrieve all nslimitidentifier object(s).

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
File Name : Invoke-ADCGetNslimitidentifierStats
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/ns/nslimitidentifier/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

