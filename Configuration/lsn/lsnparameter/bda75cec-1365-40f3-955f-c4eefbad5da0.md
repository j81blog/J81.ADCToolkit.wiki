---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCGetLsnparameter

## SYNOPSIS
Get Lsn configuration object(s).

## SYNTAX

```
Invoke-ADCGetLsnparameter [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

## DESCRIPTION
Configuration for LSN parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLsnparameter
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLsnparameter -GetAll
```

Get all lsnparameter data.

### EXAMPLE 3
```
Invoke-ADCGetLsnparameter -name <string>
```

Get lsnparameter object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetLsnparameter -Filter @{ 'name'='<value>' }
```

Get lsnparameter data with a filter.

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
Retrieve all lsnparameter object(s).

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
File Name : Invoke-ADCGetLsnparameter
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsnparameter/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

