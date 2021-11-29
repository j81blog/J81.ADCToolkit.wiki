# Invoke-ADCGetIpsetnsip6binding

## SYNOPSIS
Get Network configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetIpsetnsip6binding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetIpsetnsip6binding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetIpsetnsip6binding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the nsip6 that can be bound to ipset.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetIpsetnsip6binding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetIpsetnsip6binding -GetAll
```

Get all ipset_nsip6_binding data.

### EXAMPLE 3
```
Invoke-ADCGetIpsetnsip6binding -Count
```

Get the number of ipset_nsip6_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetIpsetnsip6binding -name <string>
```

Get ipset_nsip6_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetIpsetnsip6binding -Filter @{ 'name'='<value>' }
```

Get ipset_nsip6_binding data with a filter.

## PARAMETERS

### -Name
Name of the IP set to which to bind IP addresses.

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
If specified, the count of the ipset_nsip6_binding object(s) will be returned.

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
Retrieve all ipset_nsip6_binding object(s).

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
File Name : Invoke-ADCGetIpsetnsip6binding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/ipset_nsip6_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

