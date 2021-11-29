# Invoke-ADCGetNsvpxparam

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNsvpxparam [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetNsvpxparam [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for "VPX" resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNsvpxparam
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNsvpxparam -GetAll
```

Get all nsvpxparam data.

### EXAMPLE 3
```
Invoke-ADCGetNsvpxparam -Count
```

Get the number of nsvpxparam objects.

### EXAMPLE 4
```
Invoke-ADCGetNsvpxparam -name <string>
```

Get nsvpxparam object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetNsvpxparam -Filter @{ 'name'='<value>' }
```

Get nsvpxparam data with a filter.

## PARAMETERS

### -Count
If specified, the count of the nsvpxparam object(s) will be returned.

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
Retrieve all nsvpxparam object(s).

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
File Name : Invoke-ADCGetNsvpxparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsvpxparam/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

