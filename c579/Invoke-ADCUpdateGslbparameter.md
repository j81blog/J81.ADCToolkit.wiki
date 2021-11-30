# Invoke-ADCUpdateGslbparameter

## SYNOPSIS
Update Global Server Load Balancing configuration Object.

## SYNTAX

```
Invoke-ADCUpdateGslbparameter [[-Ldnsentrytimeout] <Double>] [[-Rtttolerance] <Double>] [[-Ldnsmask] <String>]
 [[-V6ldnsmasklen] <Double>] [[-Ldnsprobeorder] <String[]>] [[-Dropldnsreq] <String>]
 [[-Gslbsvcstatedelaytime] <Double>] [[-Svcstatelearningtime] <Double>] [[-Automaticconfigsync] <String>]
 [[-Mepkeepalivetimeout] <Double>] [[-Gslbsyncinterval] <Double>] [[-Gslbsyncmode] <String>]
 [[-Gslbsynclocfiles] <String>] [[-Gslbconfigsyncmonitor] <String>] [[-Gslbsyncsaveconfigcommand] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for GSLB parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateGslbparameter
```

An example how to update gslbparameter configuration Object(s).

## PARAMETERS

### -Ldnsentrytimeout
Time, in seconds, after which an inactive LDNS entry is removed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rtttolerance
Tolerance, in milliseconds, for newly learned round-trip time (RTT) values.
If the difference between the old RTT value and the newly computed RTT value is less than or equal to the specified tolerance value, the LDNS entry in the network metric table is not updated with the new RTT value.
Prevents the exchange of metrics when variations in RTT values are negligible.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ldnsmask
The IPv4 network mask with which to create LDNS entries.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -V6ldnsmasklen
Mask for creating LDNS entries for IPv6 source addresses.
The mask is defined as the number of leading bits to consider, in the source IP address, when creating an LDNS entry.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ldnsprobeorder
Order in which monitors should be initiated to calculate RTT. 
Possible values = PING, DNS, TCP

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dropldnsreq
Drop LDNS requests if round-trip time (RTT) information is not available. 
Possible values = ENABLED, DISABLED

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

### -Gslbsvcstatedelaytime
Amount of delay in updating the state of GSLB service to DOWN when MEP goes down. 
This parameter is applicable only if monitors are not bound to GSLB services.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Svcstatelearningtime
Time (in seconds) within which local or child site services remain in learning phase.
GSLB site will enter the learning phase after reboot, HA failover, Cluster GSLB owner node changes or MEP being enabled on local node.
Backup parent (if configured) will selectively move the adopted children's GSLB services to learning phase when primary parent goes down.
While a service is in learning period, remote site will not honour the state and stats got through MEP for that service.
State can be learnt from health monitor if bound explicitly.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Automaticconfigsync
GSLB configuration will be synced automatically to remote gslb sites if enabled. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Mepkeepalivetimeout
Time duartion (in seconds) during which if no new packets received by Local gslb site from Remote gslb site then mark the MEP connection DOWN.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Gslbsyncinterval
Time duartion (in seconds) for which the gslb sync process will wait before checking for config changes.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Gslbsyncmode
Mode in which configuration will be synced from master site to remote sites. 
Possible values = IncrementalSync, FullSync

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Gslbsynclocfiles
If disabled, Location files will not be synced to the remote sites as part of automatic sync. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Gslbconfigsyncmonitor
If enabled, remote gslb site's rsync port will be monitored and site is considered for configuration sync only when the monitor is successful. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Gslbsyncsaveconfigcommand
If enabled, 'save ns config' command will be treated as other GSLB commands and synced to GSLB nodes when auto gslb sync option is enabled. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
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
File Name : Invoke-ADCUpdateGslbparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/gslb/gslbparameter/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

