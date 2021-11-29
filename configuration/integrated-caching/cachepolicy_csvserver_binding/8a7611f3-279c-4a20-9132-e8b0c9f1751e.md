# Invoke-ADCGetCachepolicycsvserverbinding

## SYNOPSIS
Get Integrated Caching configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetCachepolicycsvserverbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetCachepolicycsvserverbinding [-Policyname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetCachepolicycsvserverbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the csvserver that can be bound to cachepolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetCachepolicycsvserverbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetCachepolicycsvserverbinding -GetAll
```

Get all cachepolicy_csvserver_binding data.

### EXAMPLE 3
```
Invoke-ADCGetCachepolicycsvserverbinding -Count
```

Get the number of cachepolicy_csvserver_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetCachepolicycsvserverbinding -name <string>
```

Get cachepolicy_csvserver_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetCachepolicycsvserverbinding -Filter @{ 'name'='<value>' }
```

Get cachepolicy_csvserver_binding data with a filter.

## PARAMETERS

### -Policyname
Name of the cache policy about which to display details.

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
If specified, the count of the cachepolicy_csvserver_binding object(s) will be returned.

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
Retrieve all cachepolicy_csvserver_binding object(s).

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
File Name : Invoke-ADCGetCachepolicycsvserverbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cache/cachepolicy_csvserver_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

