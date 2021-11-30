# Invoke-ADCGetSslservicesslcipherbinding

## SYNOPSIS
Get SSL configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSslservicesslcipherbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetSslservicesslcipherbinding [-Servicename <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetSslservicesslcipherbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the sslcipher that can be bound to sslservice.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSslservicesslcipherbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSslservicesslcipherbinding -GetAll
```

Get all sslservice_sslcipher_binding data.

### EXAMPLE 3
```
Invoke-ADCGetSslservicesslcipherbinding -Count
```

Get the number of sslservice_sslcipher_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetSslservicesslcipherbinding -name <string>
```

Get sslservice_sslcipher_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetSslservicesslcipherbinding -Filter @{ 'name'='<value>' }
```

Get sslservice_sslcipher_binding data with a filter.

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
If specified, the count of the sslservice_sslcipher_binding object(s) will be returned.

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
Retrieve all sslservice_sslcipher_binding object(s).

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
File Name : Invoke-ADCGetSslservicesslcipherbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslservice_sslcipher_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

