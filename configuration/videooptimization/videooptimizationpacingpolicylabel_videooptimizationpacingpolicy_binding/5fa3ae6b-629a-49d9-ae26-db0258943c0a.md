# Invoke-ADCGetVideooptimizationpacingpolicylabelvideooptimizationpacingpolicybinding

## SYNOPSIS
Get VideoOptimization configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVideooptimizationpacingpolicylabelvideooptimizationpacingpolicybinding [-Filter <Hashtable>]
 [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetVideooptimizationpacingpolicylabelvideooptimizationpacingpolicybinding [-Labelname <String>]
 [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetVideooptimizationpacingpolicylabelvideooptimizationpacingpolicybinding [-Count]
 [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the videooptimizationpacingpolicy that can be bound to videooptimizationpacingpolicylabel.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVideooptimizationpacingpolicylabelvideooptimizationpacingpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVideooptimizationpacingpolicylabelvideooptimizationpacingpolicybinding -GetAll
```

Get all videooptimizationpacingpolicylabel_videooptimizationpacingpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetVideooptimizationpacingpolicylabelvideooptimizationpacingpolicybinding -Count
```

Get the number of videooptimizationpacingpolicylabel_videooptimizationpacingpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetVideooptimizationpacingpolicylabelvideooptimizationpacingpolicybinding -name <string>
```

Get videooptimizationpacingpolicylabel_videooptimizationpacingpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetVideooptimizationpacingpolicylabelvideooptimizationpacingpolicybinding -Filter @{ 'name'='<value>' }
```

Get videooptimizationpacingpolicylabel_videooptimizationpacingpolicy_binding data with a filter.

## PARAMETERS

### -Labelname
Name of the videooptimization pacing policy label to which to bind the policy.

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
If specified, the count of the videooptimizationpacingpolicylabel_videooptimizationpacingpolicy_binding object(s) will be returned.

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
Retrieve all videooptimizationpacingpolicylabel_videooptimizationpacingpolicy_binding object(s).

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
File Name : Invoke-ADCGetVideooptimizationpacingpolicylabelvideooptimizationpacingpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/videooptimization/videooptimizationpacingpolicylabel_videooptimizationpacingpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

