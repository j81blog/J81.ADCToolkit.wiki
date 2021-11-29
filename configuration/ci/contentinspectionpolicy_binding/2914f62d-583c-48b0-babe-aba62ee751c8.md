# Invoke-ADCGetContentinspectionpolicybinding

## SYNOPSIS
Get CI configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetContentinspectionpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetContentinspectionpolicybinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to contentinspectionpolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetContentinspectionpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetContentinspectionpolicybinding -GetAll
```

Get all contentinspectionpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetContentinspectionpolicybinding -name <string>
```

Get contentinspectionpolicy_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetContentinspectionpolicybinding -Filter @{ 'name'='<value>' }
```

Get contentinspectionpolicy_binding data with a filter.

## PARAMETERS

### -Name
Name of the contentInspection policy for which to display settings.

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
Retrieve all contentinspectionpolicy_binding object(s).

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
File Name : Invoke-ADCGetContentinspectionpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/contentinspection/contentinspectionpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

