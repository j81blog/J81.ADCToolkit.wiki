# Invoke-ADCGetPolicydatasetvaluebinding

## SYNOPSIS
Get Policy configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetPolicydatasetvaluebinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetPolicydatasetvaluebinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetPolicydatasetvaluebinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the value that can be bound to policydataset.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetPolicydatasetvaluebinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetPolicydatasetvaluebinding -GetAll
```

Get all policydataset_value_binding data.

### EXAMPLE 3
```
Invoke-ADCGetPolicydatasetvaluebinding -Count
```

Get the number of policydataset_value_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetPolicydatasetvaluebinding -name <string>
```

Get policydataset_value_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetPolicydatasetvaluebinding -Filter @{ 'name'='<value>' }
```

Get policydataset_value_binding data with a filter.

## PARAMETERS

### -Name
Name of the dataset to which to bind the value.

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
If specified, the count of the policydataset_value_binding object(s) will be returned.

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
Retrieve all policydataset_value_binding object(s).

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
File Name : Invoke-ADCGetPolicydatasetvaluebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/policy/policydataset_value_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

