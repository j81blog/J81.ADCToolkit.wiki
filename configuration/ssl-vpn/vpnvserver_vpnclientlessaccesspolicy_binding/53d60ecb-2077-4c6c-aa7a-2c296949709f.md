# Invoke-ADCGetVpnvservervpnclientlessaccesspolicybinding

## SYNOPSIS
Get SSL VPN configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVpnvservervpnclientlessaccesspolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetVpnvservervpnclientlessaccesspolicybinding [-Name <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetVpnvservervpnclientlessaccesspolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the vpnclientlessaccesspolicy that can be bound to vpnvserver.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVpnvservervpnclientlessaccesspolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVpnvservervpnclientlessaccesspolicybinding -GetAll
```

Get all vpnvserver_vpnclientlessaccesspolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetVpnvservervpnclientlessaccesspolicybinding -Count
```

Get the number of vpnvserver_vpnclientlessaccesspolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetVpnvservervpnclientlessaccesspolicybinding -name <string>
```

Get vpnvserver_vpnclientlessaccesspolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetVpnvservervpnclientlessaccesspolicybinding -Filter @{ 'name'='<value>' }
```

Get vpnvserver_vpnclientlessaccesspolicy_binding data with a filter.

## PARAMETERS

### -Name
Name of the virtual server.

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
If specified, the count of the vpnvserver_vpnclientlessaccesspolicy_binding object(s) will be returned.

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
Retrieve all vpnvserver_vpnclientlessaccesspolicy_binding object(s).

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
File Name : Invoke-ADCGetVpnvservervpnclientlessaccesspolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/vpn/vpnvserver_vpnclientlessaccesspolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

