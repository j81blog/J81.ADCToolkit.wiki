# Invoke-ADCGetBridgegroupnsipbinding

## SYNOPSIS
Get Network configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetBridgegroupnsipbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetBridgegroupnsipbinding [-Id <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetBridgegroupnsipbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the nsip that can be bound to bridgegroup.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetBridgegroupnsipbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetBridgegroupnsipbinding -GetAll
```

Get all bridgegroup_nsip_binding data.

### EXAMPLE 3
```
Invoke-ADCGetBridgegroupnsipbinding -Count
```

Get the number of bridgegroup_nsip_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetBridgegroupnsipbinding -name <string>
```

Get bridgegroup_nsip_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetBridgegroupnsipbinding -Filter @{ 'name'='<value>' }
```

Get bridgegroup_nsip_binding data with a filter.

## PARAMETERS

### -Id
The integer that uniquely identifies the bridge group.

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
If specified, the count of the bridgegroup_nsip_binding object(s) will be returned.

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
Retrieve all bridgegroup_nsip_binding object(s).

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
File Name : Invoke-ADCGetBridgegroupnsipbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/bridgegroup_nsip_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

