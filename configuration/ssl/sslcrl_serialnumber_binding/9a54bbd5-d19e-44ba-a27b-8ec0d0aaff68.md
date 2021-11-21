# Invoke-ADCGetSslcrlserialnumberbinding

## SYNOPSIS
Get SSL configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSslcrlserialnumberbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetSslcrlserialnumberbinding [-Crlname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetSslcrlserialnumberbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the serialnumber that can be bound to sslcrl.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSslcrlserialnumberbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSslcrlserialnumberbinding -GetAll
```

Get all sslcrl_serialnumber_binding data.

### EXAMPLE 3
```
Invoke-ADCGetSslcrlserialnumberbinding -Count
```

Get the number of sslcrl_serialnumber_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetSslcrlserialnumberbinding -name <string>
```

Get sslcrl_serialnumber_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetSslcrlserialnumberbinding -Filter @{ 'name'='<value>' }
```

Get sslcrl_serialnumber_binding data with a filter.

## PARAMETERS

### -Crlname
Name of the CRL for which to show detailed information.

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
If specified, the count of the sslcrl_serialnumber_binding object(s) will be returned.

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
Retrieve all sslcrl_serialnumber_binding object(s).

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
File Name : Invoke-ADCGetSslcrlserialnumberbinding
Version   : v2111.2111
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslcrl_serialnumber_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

