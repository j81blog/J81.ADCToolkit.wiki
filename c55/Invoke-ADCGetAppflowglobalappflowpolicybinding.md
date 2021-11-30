# Invoke-ADCGetAppflowglobalappflowpolicybinding

## SYNOPSIS
Get Appflow configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAppflowglobalappflowpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAppflowglobalappflowpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the appflowpolicy that can be bound to appflowglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAppflowglobalappflowpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAppflowglobalappflowpolicybinding -GetAll
```

Get all appflowglobal_appflowpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAppflowglobalappflowpolicybinding -Count
```

Get the number of appflowglobal_appflowpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetAppflowglobalappflowpolicybinding -name <string>
```

Get appflowglobal_appflowpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAppflowglobalappflowpolicybinding -Filter @{ 'name'='<value>' }
```

Get appflowglobal_appflowpolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the appflowglobal_appflowpolicy_binding object(s) will be returned.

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
Retrieve all appflowglobal_appflowpolicy_binding object(s).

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
File Name : Invoke-ADCGetAppflowglobalappflowpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appflow/appflowglobal_appflowpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

