# Invoke-ADCGetVideooptimizationglobaldetectionvideooptimizationdetectionpolicybinding

## SYNOPSIS
Get VideoOptimization configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVideooptimizationglobaldetectionvideooptimizationdetectionpolicybinding [-Filter <Hashtable>]
 [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetVideooptimizationglobaldetectionvideooptimizationdetectionpolicybinding [-Count]
 [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the videooptimizationdetectionpolicy that can be bound to videooptimizationglobaldetection.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVideooptimizationglobaldetectionvideooptimizationdetectionpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVideooptimizationglobaldetectionvideooptimizationdetectionpolicybinding -GetAll
```

Get all videooptimizationglobaldetection_videooptimizationdetectionpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetVideooptimizationglobaldetectionvideooptimizationdetectionpolicybinding -Count
```

Get the number of videooptimizationglobaldetection_videooptimizationdetectionpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetVideooptimizationglobaldetectionvideooptimizationdetectionpolicybinding -name <string>
```

Get videooptimizationglobaldetection_videooptimizationdetectionpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetVideooptimizationglobaldetectionvideooptimizationdetectionpolicybinding -Filter @{ 'name'='<value>' }
```

Get videooptimizationglobaldetection_videooptimizationdetectionpolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the videooptimizationglobaldetection_videooptimizationdetectionpolicy_binding object(s) will be returned.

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
Retrieve all videooptimizationglobaldetection_videooptimizationdetectionpolicy_binding object(s).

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
File Name : Invoke-ADCGetVideooptimizationglobaldetectionvideooptimizationdetectionpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/videooptimization/videooptimizationglobaldetection_videooptimizationdetectionpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

