# Invoke-ADCGetClusternodegroupgslbsitebinding

## SYNOPSIS
Get cluster configuration object(s).

## SYNTAX

```
Invoke-ADCGetClusternodegroupgslbsitebinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the gslbsite that can be bound to clusternodegroup.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetClusternodegroupgslbsitebinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetClusternodegroupgslbsitebinding -GetAll
```

Get all clusternodegroup_gslbsite_binding data.

### EXAMPLE 3
```
Invoke-ADCGetClusternodegroupgslbsitebinding -Count
```

Get the number of clusternodegroup_gslbsite_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetClusternodegroupgslbsitebinding -name <string>
```

Get clusternodegroup_gslbsite_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetClusternodegroupgslbsitebinding -Filter @{ 'name'='<value>' }
```

Get clusternodegroup_gslbsite_binding data with a filter.

## PARAMETERS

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
Retrieve all clusternodegroup_gslbsite_binding object(s).

```yaml
Type: SwitchParameter
Parameter Sets: (All)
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
File Name : Invoke-ADCGetClusternodegroupgslbsitebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cluster/clusternodegroup_gslbsite_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

