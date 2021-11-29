# Invoke-ADCGetVpnpcoipprofile

## SYNOPSIS
Get SSL VPN configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVpnpcoipprofile [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetVpnpcoipprofile [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetVpnpcoipprofile [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetVpnpcoipprofile [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for PCoIP session profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVpnpcoipprofile
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVpnpcoipprofile -GetAll
```

Get all vpnpcoipprofile data.

### EXAMPLE 3
```
Invoke-ADCGetVpnpcoipprofile -Count
```

Get the number of vpnpcoipprofile objects.

### EXAMPLE 4
```
Invoke-ADCGetVpnpcoipprofile -name <string>
```

Get vpnpcoipprofile object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetVpnpcoipprofile -Filter @{ 'name'='<value>' }
```

Get vpnpcoipprofile data with a filter.

## PARAMETERS

### -Name
name of PCoIP profile.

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
If specified, the count of the vpnpcoipprofile object(s) will be returned.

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
Retrieve all vpnpcoipprofile object(s).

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
Parameter Sets: GetAll, Get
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
File Name : Invoke-ADCGetVpnpcoipprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/vpn/vpnpcoipprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

