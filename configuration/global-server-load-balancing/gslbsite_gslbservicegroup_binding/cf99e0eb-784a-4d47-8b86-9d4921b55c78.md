# Invoke-ADCGetGslbsitegslbservicegroupbinding

## SYNOPSIS
Get Global Server Load Balancing configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetGslbsitegslbservicegroupbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetGslbsitegslbservicegroupbinding [-Sitename <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetGslbsitegslbservicegroupbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the gslbservicegroup that can be bound to gslbsite.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetGslbsitegslbservicegroupbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetGslbsitegslbservicegroupbinding -GetAll
```

Get all gslbsite_gslbservicegroup_binding data.

### EXAMPLE 3
```
Invoke-ADCGetGslbsitegslbservicegroupbinding -Count
```

Get the number of gslbsite_gslbservicegroup_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetGslbsitegslbservicegroupbinding -name <string>
```

Get gslbsite_gslbservicegroup_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetGslbsitegslbservicegroupbinding -Filter @{ 'name'='<value>' }
```

Get gslbsite_gslbservicegroup_binding data with a filter.

## PARAMETERS

### -Sitename
Name of the GSLB site.
If you specify a site name, details of all the site's constituent services are also displayed.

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
If specified, the count of the gslbsite_gslbservicegroup_binding object(s) will be returned.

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
Retrieve all gslbsite_gslbservicegroup_binding object(s).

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
File Name : Invoke-ADCGetGslbsitegslbservicegroupbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/gslb/gslbsite_gslbservicegroup_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

