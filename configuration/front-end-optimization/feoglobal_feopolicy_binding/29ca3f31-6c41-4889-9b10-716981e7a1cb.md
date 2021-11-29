# Invoke-ADCGetFeoglobalfeopolicybinding

## SYNOPSIS
Get Front configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetFeoglobalfeopolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetFeoglobalfeopolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the feopolicy that can be bound to feoglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetFeoglobalfeopolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetFeoglobalfeopolicybinding -GetAll
```

Get all feoglobal_feopolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetFeoglobalfeopolicybinding -Count
```

Get the number of feoglobal_feopolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetFeoglobalfeopolicybinding -name <string>
```

Get feoglobal_feopolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetFeoglobalfeopolicybinding -Filter @{ 'name'='<value>' }
```

Get feoglobal_feopolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the feoglobal_feopolicy_binding object(s) will be returned.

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
Retrieve all feoglobal_feopolicy_binding object(s).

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
File Name : Invoke-ADCGetFeoglobalfeopolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/feo/feoglobal_feopolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

