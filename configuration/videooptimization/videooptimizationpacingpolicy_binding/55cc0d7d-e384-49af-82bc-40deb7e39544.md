# Invoke-ADCGetVideooptimizationpacingpolicybinding

## SYNOPSIS
Get VideoOptimization configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVideooptimizationpacingpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetVideooptimizationpacingpolicybinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to videooptimizationpacingpolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVideooptimizationpacingpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVideooptimizationpacingpolicybinding -GetAll
```

Get all videooptimizationpacingpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetVideooptimizationpacingpolicybinding -name <string>
```

Get videooptimizationpacingpolicy_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetVideooptimizationpacingpolicybinding -Filter @{ 'name'='<value>' }
```

Get videooptimizationpacingpolicy_binding data with a filter.

## PARAMETERS

### -Name
Name of the videooptimization pacing policy for which to display settings.Must provide policy name.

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
Retrieve all videooptimizationpacingpolicy_binding object(s).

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
File Name : Invoke-ADCGetVideooptimizationpacingpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/videooptimization/videooptimizationpacingpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

