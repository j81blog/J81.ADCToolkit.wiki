---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCGetNssourceroutecachetable

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNssourceroutecachetable [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetNssourceroutecachetable [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Source IP Mac Cache Table.
resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNssourceroutecachetable
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNssourceroutecachetable -GetAll
```

Get all nssourceroutecachetable data.

### EXAMPLE 3
```
Invoke-ADCGetNssourceroutecachetable -Count
```

Get the number of nssourceroutecachetable objects.

### EXAMPLE 4
```
Invoke-ADCGetNssourceroutecachetable -name <string>
```

Get nssourceroutecachetable object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetNssourceroutecachetable -Filter @{ 'name'='<value>' }
```

Get nssourceroutecachetable data with a filter.

## PARAMETERS

### -Count
If specified, the count of the nssourceroutecachetable object(s) will be returned.

```yaml
Type: SwitchParameter
Parameter Sets: Count
Aliases:

Required: True
Position: Named
Default value: False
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
Retrieve all nssourceroutecachetable object(s).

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
File Name : Invoke-ADCGetNssourceroutecachetable
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nssourceroutecachetable/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

