# Invoke-ADCUpdateIptunnelparam

## SYNOPSIS
Update Network configuration Object.

## SYNTAX

```
Invoke-ADCUpdateIptunnelparam [[-Srcip] <String>] [[-Dropfrag] <String>] [[-Dropfragcputhreshold] <Double>]
 [[-Srciproundrobin] <String>] [[-Enablestrictrx] <String>] [[-Enablestricttx] <String>] [[-Mac] <String>]
 [[-Useclientsourceip] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for ip tunnel parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateIptunnelparam
```

An example how to update iptunnelparam configuration Object(s).

## PARAMETERS

### -Srcip
Common source-IP address for all tunnels.
For a specific tunnel, this global setting is overridden if you have specified another source IP address.
Must be a MIP or SNIP address.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dropfrag
Drop any IP packet that requires fragmentation before it is sent through the tunnel. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dropfragcputhreshold
Threshold value, as a percentage of CPU usage, at which to drop packets that require fragmentation to use the IP tunnel.
Applies only if dropFragparameter is set to NO.
The default value, 0, specifies that this parameter is not set.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Srciproundrobin
Use a different source IP address for each new session through a particular IP tunnel, as determined by round robin selection of one of the SNIP addresses.
This setting is ignored if a common global source IP address has been specified for all the IP tunnels.
This setting does not apply to a tunnel for which a source IP address has been specified. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Enablestrictrx
Strict PBR check for IPSec packets received through tunnel. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Enablestricttx
Strict PBR check for packets to be sent IPSec protected. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Mac
The shared MAC used for shared IP between cluster nodes/HA peers.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Useclientsourceip
Use client source IP as source IP for outer tunnel IP header. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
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
File Name : Invoke-ADCUpdateIptunnelparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/iptunnelparam/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

