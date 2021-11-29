# Invoke-ADCGetContentinspectionpolicylabelbinding

## SYNOPSIS
Get CI configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetContentinspectionpolicylabelbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetContentinspectionpolicylabelbinding [-Labelname <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to contentinspectionpolicylabel.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetContentinspectionpolicylabelbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetContentinspectionpolicylabelbinding -GetAll
```

Get all contentinspectionpolicylabel_binding data.

### EXAMPLE 3
```
Invoke-ADCGetContentinspectionpolicylabelbinding -name <string>
```

Get contentinspectionpolicylabel_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetContentinspectionpolicylabelbinding -Filter @{ 'name'='<value>' }
```

Get contentinspectionpolicylabel_binding data with a filter.

## PARAMETERS

### -Labelname
Name of the contentInspection policy label.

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
Retrieve all contentinspectionpolicylabel_binding object(s).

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
File Name : Invoke-ADCGetContentinspectionpolicylabelbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/contentinspection/contentinspectionpolicylabel_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

