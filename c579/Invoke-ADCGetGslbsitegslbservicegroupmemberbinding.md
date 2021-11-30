# Invoke-ADCGetGslbsitegslbservicegroupmemberbinding

## SYNOPSIS
Get Global Server Load Balancing configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetGslbsitegslbservicegroupmemberbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetGslbsitegslbservicegroupmemberbinding [-Sitename <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetGslbsitegslbservicegroupmemberbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the gslbservicegroupmember that can be bound to gslbsite.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetGslbsitegslbservicegroupmemberbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetGslbsitegslbservicegroupmemberbinding -GetAll
```

Get all gslbsite_gslbservicegroupmember_binding data.

### EXAMPLE 3
```
Invoke-ADCGetGslbsitegslbservicegroupmemberbinding -Count
```

Get the number of gslbsite_gslbservicegroupmember_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetGslbsitegslbservicegroupmemberbinding -name <string>
```

Get gslbsite_gslbservicegroupmember_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetGslbsitegslbservicegroupmemberbinding -Filter @{ 'name'='<value>' }
```

Get gslbsite_gslbservicegroupmember_binding data with a filter.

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
If specified, the count of the gslbsite_gslbservicegroupmember_binding object(s) will be returned.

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
Retrieve all gslbsite_gslbservicegroupmember_binding object(s).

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
File Name : Invoke-ADCGetGslbsitegslbservicegroupmemberbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/gslb/gslbsite_gslbservicegroupmember_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

