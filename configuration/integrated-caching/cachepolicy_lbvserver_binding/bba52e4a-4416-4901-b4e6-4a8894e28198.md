# Invoke-ADCGetCachepolicylbvserverbinding

## SYNOPSIS
Get Integrated Caching configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetCachepolicylbvserverbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetCachepolicylbvserverbinding [-Policyname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetCachepolicylbvserverbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the lbvserver that can be bound to cachepolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetCachepolicylbvserverbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetCachepolicylbvserverbinding -GetAll
```

Get all cachepolicy_lbvserver_binding data.

### EXAMPLE 3
```
Invoke-ADCGetCachepolicylbvserverbinding -Count
```

Get the number of cachepolicy_lbvserver_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetCachepolicylbvserverbinding -name <string>
```

Get cachepolicy_lbvserver_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetCachepolicylbvserverbinding -Filter @{ 'name'='<value>' }
```

Get cachepolicy_lbvserver_binding data with a filter.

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
If specified, the count of the cachepolicy_lbvserver_binding object(s) will be returned.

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
Retrieve all cachepolicy_lbvserver_binding object(s).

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
File Name : Invoke-ADCGetCachepolicylbvserverbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cache/cachepolicy_lbvserver_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

