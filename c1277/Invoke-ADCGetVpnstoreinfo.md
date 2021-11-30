# Invoke-ADCGetVpnstoreinfo

## SYNOPSIS
Get SSL VPN configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVpnstoreinfo [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetVpnstoreinfo [-Url <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Store information for a URL resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVpnstoreinfo
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVpnstoreinfo -GetAll
```

Get all vpnstoreinfo data.

### EXAMPLE 3
```
Invoke-ADCGetVpnstoreinfo -Count
```

Get the number of vpnstoreinfo objects.

### EXAMPLE 4
```
Invoke-ADCGetVpnstoreinfo -name <string>
```

Get vpnstoreinfo object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetVpnstoreinfo -Filter @{ 'name'='<value>' }
```

Get vpnstoreinfo data with a filter.

## PARAMETERS

### -Url
StoreFront URL to be scanned.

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
Retrieve all vpnstoreinfo object(s).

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

### -ViewSummary
When specified, only a summary of information is returned.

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
File Name : Invoke-ADCGetVpnstoreinfo
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/vpn/vpnstoreinfo/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

