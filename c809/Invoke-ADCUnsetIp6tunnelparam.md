# Invoke-ADCUnsetIp6tunnelparam

## SYNOPSIS
Unset Network configuration Object.

## SYNTAX

```
Invoke-ADCUnsetIp6tunnelparam [[-srcip] <Boolean>] [[-dropfrag] <Boolean>] [[-dropfragcputhreshold] <Boolean>]
 [[-srciproundrobin] <Boolean>] [[-useclientsourceipv6] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for ip6 tunnel parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetIp6tunnelparam
```

An example how to unset ip6tunnelparam configuration Object(s).

## PARAMETERS

### -srcip
Common source IPv6 address for all IPv6 tunnels.
Must be a SNIP6 or VIP6 address.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dropfrag
Drop any packet that requires fragmentation. 
Possible values = YES, NO

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dropfragcputhreshold
Threshold value, as a percentage of CPU usage, at which to drop packets that require fragmentation.
Applies only if dropFragparameter is set to NO.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -srciproundrobin
Use a different source IPv6 address for each new session through a particular IPv6 tunnel, as determined by round robin selection of one of the SNIP6 addresses.
This setting is ignored if a common global source IPv6 address has been specified for all the IPv6 tunnels.
This setting does not apply to a tunnel for which a source IPv6 address has been specified. 
Possible values = YES, NO

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -useclientsourceipv6
Use client source IPv6 address as source IPv6 address for outer tunnel IPv6 header. 
Possible values = YES, NO

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCUnsetIp6tunnelparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/ip6tunnelparam
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

