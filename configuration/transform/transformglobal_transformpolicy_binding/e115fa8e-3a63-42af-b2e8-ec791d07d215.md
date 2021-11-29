# Invoke-ADCGetTransformglobaltransformpolicybinding

## SYNOPSIS
Get Transform configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetTransformglobaltransformpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetTransformglobaltransformpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the transformpolicy that can be bound to transformglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetTransformglobaltransformpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetTransformglobaltransformpolicybinding -GetAll
```

Get all transformglobal_transformpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetTransformglobaltransformpolicybinding -Count
```

Get the number of transformglobal_transformpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetTransformglobaltransformpolicybinding -name <string>
```

Get transformglobal_transformpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetTransformglobaltransformpolicybinding -Filter @{ 'name'='<value>' }
```

Get transformglobal_transformpolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the transformglobal_transformpolicy_binding object(s) will be returned.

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
Retrieve all transformglobal_transformpolicy_binding object(s).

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
File Name : Invoke-ADCGetTransformglobaltransformpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/transform/transformglobal_transformpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

