# Invoke-ADCGetNslimitidentifiernslimitsessionsbinding

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNslimitidentifiernslimitsessionsbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetNslimitidentifiernslimitsessionsbinding [-Limitidentifier <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetNslimitidentifiernslimitsessionsbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the nslimitsessions that can be bound to nslimitidentifier.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNslimitidentifiernslimitsessionsbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNslimitidentifiernslimitsessionsbinding -GetAll
```

Get all nslimitidentifier_nslimitsessions_binding data.

### EXAMPLE 3
```
Invoke-ADCGetNslimitidentifiernslimitsessionsbinding -Count
```

Get the number of nslimitidentifier_nslimitsessions_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetNslimitidentifiernslimitsessionsbinding -name <string>
```

Get nslimitidentifier_nslimitsessions_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetNslimitidentifiernslimitsessionsbinding -Filter @{ 'name'='<value>' }
```

Get nslimitidentifier_nslimitsessions_binding data with a filter.

## PARAMETERS

### -Limitidentifier
Name of the rate limit identifier about which to display information.
If a name is not provided, information about all rate limit identifiers is shown.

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

### -Count
If specified, the count of the nslimitidentifier_nslimitsessions_binding object(s) will be returned.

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
Retrieve all nslimitidentifier_nslimitsessions_binding object(s).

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
File Name : Invoke-ADCGetNslimitidentifiernslimitsessionsbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nslimitidentifier_nslimitsessions_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

