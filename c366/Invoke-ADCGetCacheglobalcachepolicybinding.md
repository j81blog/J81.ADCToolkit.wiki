# Invoke-ADCGetCacheglobalcachepolicybinding

## SYNOPSIS
Get Integrated Caching configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetCacheglobalcachepolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetCacheglobalcachepolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the cachepolicy that can be bound to cacheglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetCacheglobalcachepolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetCacheglobalcachepolicybinding -GetAll
```

Get all cacheglobal_cachepolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetCacheglobalcachepolicybinding -Count
```

Get the number of cacheglobal_cachepolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetCacheglobalcachepolicybinding -name <string>
```

Get cacheglobal_cachepolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetCacheglobalcachepolicybinding -Filter @{ 'name'='<value>' }
```

Get cacheglobal_cachepolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the cacheglobal_cachepolicy_binding object(s) will be returned.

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
Retrieve all cacheglobal_cachepolicy_binding object(s).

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
File Name : Invoke-ADCGetCacheglobalcachepolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cache/cacheglobal_cachepolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

