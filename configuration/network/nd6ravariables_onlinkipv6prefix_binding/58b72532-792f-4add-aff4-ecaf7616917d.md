# Invoke-ADCGetNd6ravariablesonlinkipv6prefixbinding

## SYNOPSIS
Get Network configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNd6ravariablesonlinkipv6prefixbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetNd6ravariablesonlinkipv6prefixbinding [-Vlan <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetNd6ravariablesonlinkipv6prefixbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the onlinkipv6prefix that can be bound to nd6ravariables.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNd6ravariablesonlinkipv6prefixbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNd6ravariablesonlinkipv6prefixbinding -GetAll
```

Get all nd6ravariables_onlinkipv6prefix_binding data.

### EXAMPLE 3
```
Invoke-ADCGetNd6ravariablesonlinkipv6prefixbinding -Count
```

Get the number of nd6ravariables_onlinkipv6prefix_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetNd6ravariablesonlinkipv6prefixbinding -name <string>
```

Get nd6ravariables_onlinkipv6prefix_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetNd6ravariablesonlinkipv6prefixbinding -Filter @{ 'name'='<value>' }
```

Get nd6ravariables_onlinkipv6prefix_binding data with a filter.

## PARAMETERS

### -Vlan
The VLAN number.

```yaml
Type: Double
Parameter Sets: GetByResource
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Count
If specified, the count of the nd6ravariables_onlinkipv6prefix_binding object(s) will be returned.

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
Retrieve all nd6ravariables_onlinkipv6prefix_binding object(s).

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
File Name : Invoke-ADCGetNd6ravariablesonlinkipv6prefixbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/nd6ravariables_onlinkipv6prefix_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

