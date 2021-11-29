# Invoke-ADCGetSslserviceecccurvebinding

## SYNOPSIS
Get SSL configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSslserviceecccurvebinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetSslserviceecccurvebinding [-Servicename <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetSslserviceecccurvebinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the ecccurve that can be bound to sslservice.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSslserviceecccurvebinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSslserviceecccurvebinding -GetAll
```

Get all sslservice_ecccurve_binding data.

### EXAMPLE 3
```
Invoke-ADCGetSslserviceecccurvebinding -Count
```

Get the number of sslservice_ecccurve_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetSslserviceecccurvebinding -name <string>
```

Get sslservice_ecccurve_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetSslserviceecccurvebinding -Filter @{ 'name'='<value>' }
```

Get sslservice_ecccurve_binding data with a filter.

## PARAMETERS

### -Servicename
Name of the SSL service for which to set advanced configuration.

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
If specified, the count of the sslservice_ecccurve_binding object(s) will be returned.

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
Retrieve all sslservice_ecccurve_binding object(s).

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
File Name : Invoke-ADCGetSslserviceecccurvebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslservice_ecccurve_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

