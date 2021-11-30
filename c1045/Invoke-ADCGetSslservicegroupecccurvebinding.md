# Invoke-ADCGetSslservicegroupecccurvebinding

## SYNOPSIS
Get SSL configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSslservicegroupecccurvebinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetSslservicegroupecccurvebinding [-Servicegroupname <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetSslservicegroupecccurvebinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the ecccurve that can be bound to sslservicegroup.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSslservicegroupecccurvebinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSslservicegroupecccurvebinding -GetAll
```

Get all sslservicegroup_ecccurve_binding data.

### EXAMPLE 3
```
Invoke-ADCGetSslservicegroupecccurvebinding -Count
```

Get the number of sslservicegroup_ecccurve_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetSslservicegroupecccurvebinding -name <string>
```

Get sslservicegroup_ecccurve_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetSslservicegroupecccurvebinding -Filter @{ 'name'='<value>' }
```

Get sslservicegroup_ecccurve_binding data with a filter.

## PARAMETERS

### -Servicegroupname
The name of the SSL service to which the SSL policy needs to be bound.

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
If specified, the count of the sslservicegroup_ecccurve_binding object(s) will be returned.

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
Retrieve all sslservicegroup_ecccurve_binding object(s).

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
File Name : Invoke-ADCGetSslservicegroupecccurvebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslservicegroup_ecccurve_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

