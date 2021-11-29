# Invoke-ADCGetNsaptlicense

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNsaptlicense [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetNsaptlicense [-Serialno <String>] [-Useproxy <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for aptlicense resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNsaptlicense
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNsaptlicense -GetAll
```

Get all nsaptlicense data.

### EXAMPLE 3
```
Invoke-ADCGetNsaptlicense -Count
```

Get the number of nsaptlicense objects.

### EXAMPLE 4
```
Invoke-ADCGetNsaptlicense -name <string>
```

Get nsaptlicense object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetNsaptlicense -Filter @{ 'name'='<value>' }
```

Get nsaptlicense data with a filter.

## PARAMETERS

### -Serialno
Hardware Serial Number/License Activation Code(LAC).

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Useproxy
Specifies whether to use the licenseproxyserver to reach the internet.
Make sure to configure licenseproxyserver to use this option. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: GetByArgument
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
Retrieve all nsaptlicense object(s).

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
File Name : Invoke-ADCGetNsaptlicense
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsaptlicense/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

