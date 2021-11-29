# Invoke-ADCGetLbmetrictablemetricbinding

## SYNOPSIS
Get Load Balancing configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLbmetrictablemetricbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLbmetrictablemetricbinding [-Metrictable <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetLbmetrictablemetricbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the metric that can be bound to lbmetrictable.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLbmetrictablemetricbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLbmetrictablemetricbinding -GetAll
```

Get all lbmetrictable_metric_binding data.

### EXAMPLE 3
```
Invoke-ADCGetLbmetrictablemetricbinding -Count
```

Get the number of lbmetrictable_metric_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetLbmetrictablemetricbinding -name <string>
```

Get lbmetrictable_metric_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetLbmetrictablemetricbinding -Filter @{ 'name'='<value>' }
```

Get lbmetrictable_metric_binding data with a filter.

## PARAMETERS

### -Metrictable
Name of the metric table.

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
If specified, the count of the lbmetrictable_metric_binding object(s) will be returned.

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
Retrieve all lbmetrictable_metric_binding object(s).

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
File Name : Invoke-ADCGetLbmetrictablemetricbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lb/lbmetrictable_metric_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

