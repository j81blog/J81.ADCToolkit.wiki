# Invoke-ADCGetGslbservicegroupgslbservicegroupmemberbinding

## SYNOPSIS
Get Global Server Load Balancing configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetGslbservicegroupgslbservicegroupmemberbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetGslbservicegroupgslbservicegroupmemberbinding [-Servicegroupname <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetGslbservicegroupgslbservicegroupmemberbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the gslbservicegroupmember that can be bound to gslbservicegroup.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetGslbservicegroupgslbservicegroupmemberbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetGslbservicegroupgslbservicegroupmemberbinding -GetAll
```

Get all gslbservicegroup_gslbservicegroupmember_binding data.

### EXAMPLE 3
```
Invoke-ADCGetGslbservicegroupgslbservicegroupmemberbinding -Count
```

Get the number of gslbservicegroup_gslbservicegroupmember_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetGslbservicegroupgslbservicegroupmemberbinding -name <string>
```

Get gslbservicegroup_gslbservicegroupmember_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetGslbservicegroupgslbservicegroupmemberbinding -Filter @{ 'name'='<value>' }
```

Get gslbservicegroup_gslbservicegroupmember_binding data with a filter.

## PARAMETERS

### -Servicegroupname
Name of the GSLB service group.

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
If specified, the count of the gslbservicegroup_gslbservicegroupmember_binding object(s) will be returned.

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
Retrieve all gslbservicegroup_gslbservicegroupmember_binding object(s).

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
File Name : Invoke-ADCGetGslbservicegroupgslbservicegroupmemberbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/gslb/gslbservicegroup_gslbservicegroupmember_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

