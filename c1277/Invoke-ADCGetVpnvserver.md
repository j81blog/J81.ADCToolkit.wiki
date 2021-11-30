# Invoke-ADCGetVpnvserver

## SYNOPSIS
Get SSL VPN configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVpnvserver [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetVpnvserver [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetVpnvserver [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetVpnvserver [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for VPN virtual server resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVpnvserver
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVpnvserver -GetAll
```

Get all vpnvserver data.

### EXAMPLE 3
```
Invoke-ADCGetVpnvserver -Count
```

Get the number of vpnvserver objects.

### EXAMPLE 4
```
Invoke-ADCGetVpnvserver -name <string>
```

Get vpnvserver object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetVpnvserver -Filter @{ 'name'='<value>' }
```

Get vpnvserver data with a filter.

## PARAMETERS

### -Name
Name for the Citrix Gateway virtual server.
Must begin with an ASCII alphabetic or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Can be changed after the virtual server is created.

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
If specified, the count of the vpnvserver object(s) will be returned.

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
Retrieve all vpnvserver object(s).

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
File Name : Invoke-ADCGetVpnvserver
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/vpn/vpnvserver/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

