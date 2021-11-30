# Invoke-ADCGetContentinspectionpolicycontentinspectionpolicylabelbinding

## SYNOPSIS
Get CI configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetContentinspectionpolicycontentinspectionpolicylabelbinding [-Filter <Hashtable>] [-GetAll]
 [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetContentinspectionpolicycontentinspectionpolicylabelbinding [-Name <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetContentinspectionpolicycontentinspectionpolicylabelbinding [-Count] [-Filter <Hashtable>]
 [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the contentinspectionpolicylabel that can be bound to contentinspectionpolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetContentinspectionpolicycontentinspectionpolicylabelbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetContentinspectionpolicycontentinspectionpolicylabelbinding -GetAll
```

Get all contentinspectionpolicy_contentinspectionpolicylabel_binding data.

### EXAMPLE 3
```
Invoke-ADCGetContentinspectionpolicycontentinspectionpolicylabelbinding -Count
```

Get the number of contentinspectionpolicy_contentinspectionpolicylabel_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetContentinspectionpolicycontentinspectionpolicylabelbinding -name <string>
```

Get contentinspectionpolicy_contentinspectionpolicylabel_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetContentinspectionpolicycontentinspectionpolicylabelbinding -Filter @{ 'name'='<value>' }
```

Get contentinspectionpolicy_contentinspectionpolicylabel_binding data with a filter.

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

### -Count
If specified, the count of the contentinspectionpolicy_contentinspectionpolicylabel_binding object(s) will be returned.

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
Retrieve all contentinspectionpolicy_contentinspectionpolicylabel_binding object(s).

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
File Name : Invoke-ADCGetContentinspectionpolicycontentinspectionpolicylabelbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/contentinspection/contentinspectionpolicy_contentinspectionpolicylabel_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

