# Invoke-ADCGetContentinspectionglobalcontentinspectionpolicybinding

## SYNOPSIS
Get CI configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetContentinspectionglobalcontentinspectionpolicybinding [-Filter <Hashtable>] [-GetAll]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetContentinspectionglobalcontentinspectionpolicybinding [-Count] [-Filter <Hashtable>]
 [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the contentinspectionpolicy that can be bound to contentinspectionglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetContentinspectionglobalcontentinspectionpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetContentinspectionglobalcontentinspectionpolicybinding -GetAll
```

Get all contentinspectionglobal_contentinspectionpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetContentinspectionglobalcontentinspectionpolicybinding -Count
```

Get the number of contentinspectionglobal_contentinspectionpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetContentinspectionglobalcontentinspectionpolicybinding -name <string>
```

Get contentinspectionglobal_contentinspectionpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetContentinspectionglobalcontentinspectionpolicybinding -Filter @{ 'name'='<value>' }
```

Get contentinspectionglobal_contentinspectionpolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the contentinspectionglobal_contentinspectionpolicy_binding object(s) will be returned.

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
Retrieve all contentinspectionglobal_contentinspectionpolicy_binding object(s).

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
File Name : Invoke-ADCGetContentinspectionglobalcontentinspectionpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/contentinspection/contentinspectionglobal_contentinspectionpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

