# Invoke-ADCGetTunnelip6Stats

## SYNOPSIS
Get Network statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetTunnelip6Stats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetTunnelip6Stats [-Tunnelip6 <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for TUNNEL Remote ip6address resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetTunnelip6Stats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetTunnelip6Stats -GetAll
```

Get all tunnelip6 data.

### EXAMPLE 3
```
Invoke-ADCGetTunnelip6Stats -name <string>
```

Get tunnelip6 object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetTunnelip6Stats -Filter @{ 'name'='<value>' }
```

Get tunnelip6 data with a filter.

## PARAMETERS

### -Tunnelip6
remote IPv6 address of the configured tunnel.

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
Retrieve all tunnelip6 object(s).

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
File Name : Invoke-ADCGetTunnelip6Stats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/network/tunnelip6/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

