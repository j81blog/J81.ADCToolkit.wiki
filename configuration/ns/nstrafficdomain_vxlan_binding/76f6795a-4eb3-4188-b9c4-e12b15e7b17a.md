# Invoke-ADCGetNstrafficdomainvxlanbinding

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNstrafficdomainvxlanbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetNstrafficdomainvxlanbinding [-Td <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetNstrafficdomainvxlanbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the vxlan that can be bound to nstrafficdomain.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNstrafficdomainvxlanbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNstrafficdomainvxlanbinding -GetAll
```

Get all nstrafficdomain_vxlan_binding data.

### EXAMPLE 3
```
Invoke-ADCGetNstrafficdomainvxlanbinding -Count
```

Get the number of nstrafficdomain_vxlan_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetNstrafficdomainvxlanbinding -name <string>
```

Get nstrafficdomain_vxlan_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetNstrafficdomainvxlanbinding -Filter @{ 'name'='<value>' }
```

Get nstrafficdomain_vxlan_binding data with a filter.

## PARAMETERS

### -Td
Integer value that uniquely identifies a traffic domain.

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
If specified, the count of the nstrafficdomain_vxlan_binding object(s) will be returned.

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
Retrieve all nstrafficdomain_vxlan_binding object(s).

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
File Name : Invoke-ADCGetNstrafficdomainvxlanbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nstrafficdomain_vxlan_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

