# Invoke-ADCGetServicegroupbinding

## SYNOPSIS
Get Basic configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetServicegroupbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetServicegroupbinding [-Servicegroupname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to servicegroup.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetServicegroupbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetServicegroupbinding -GetAll
```

Get all servicegroup_binding data.

### EXAMPLE 3
```
Invoke-ADCGetServicegroupbinding -name <string>
```

Get servicegroup_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetServicegroupbinding -Filter @{ 'name'='<value>' }
```

Get servicegroup_binding data with a filter.

## PARAMETERS

### -Servicegroupname
Name of the service group.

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
Retrieve all servicegroup_binding object(s).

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
File Name : Invoke-ADCGetServicegroupbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/basic/servicegroup_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

