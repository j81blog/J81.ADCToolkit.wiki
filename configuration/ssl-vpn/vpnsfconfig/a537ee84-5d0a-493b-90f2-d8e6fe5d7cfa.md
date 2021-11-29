# Invoke-ADCGetVpnsfconfig

## SYNOPSIS
Get SSL VPN configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVpnsfconfig [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetVpnsfconfig [-Vserver <String[]>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetVpnsfconfig [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Create a StoreFront configuration file resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVpnsfconfig
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVpnsfconfig -GetAll
```

Get all vpnsfconfig data.

### EXAMPLE 3
```
Invoke-ADCGetVpnsfconfig -Count
```

Get the number of vpnsfconfig objects.

### EXAMPLE 4
```
Invoke-ADCGetVpnsfconfig -name <string>
```

Get vpnsfconfig object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetVpnsfconfig -Filter @{ 'name'='<value>' }
```

Get vpnsfconfig data with a filter.

## PARAMETERS

### -Vserver
Name of Gateway virtual server.

```yaml
Type: String[]
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Count
If specified, the count of the vpnsfconfig object(s) will be returned.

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
Retrieve all vpnsfconfig object(s).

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
File Name : Invoke-ADCGetVpnsfconfig
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/vpn/vpnsfconfig/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

