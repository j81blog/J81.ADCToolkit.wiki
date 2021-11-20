---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCUnsetL2param

## SYNOPSIS
Unset Network configuration Object.

## SYNTAX

```
Invoke-ADCUnsetL2param [[-mbfpeermacupdate] <Boolean>] [[-maxbridgecollision] <Boolean>]
 [[-bdggrpproxyarp] <Boolean>] [[-bdgsetting] <Boolean>] [[-garponvridintf] <Boolean>]
 [[-macmodefwdmypkt] <Boolean>] [[-usemymac] <Boolean>] [[-proxyarp] <Boolean>] [[-garpreply] <Boolean>]
 [[-mbfinstlearning] <Boolean>] [[-rstintfonhafo] <Boolean>] [[-skipproxyingbsdtraffic] <Boolean>]
 [[-returntoethernetsender] <Boolean>] [[-stopmacmoveupdate] <Boolean>] [[-bridgeagetimeout] <Boolean>]
 [[-usenetprofilebsdtraffic] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Layer 2 related parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetL2param
```

An example how to unset l2param configuration Object(s).

## PARAMETERS

### -mbfpeermacupdate
When mbf_instant_learning is enabled, learn any changes in peer's MAC after this time interval, which is in 10ms ticks.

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

### -maxbridgecollision
Maximum bridge collision for loop detection .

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

### -bdggrpproxyarp
Set/reset proxy ARP in bridge group deployment. 
Possible values = ENABLED, DISABLED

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

### -bdgsetting
Bridging settings for C2C behavior.
If enabled, each PE will learn MAC entries independently.
Otherwise, when L2 mode is ON, learned MAC entries on a PE will be broadcasted to all other PEs. 
Possible values = ENABLED, DISABLED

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

### -garponvridintf
Send GARP messagess on VRID-configured interfaces upon failover . 
Possible values = ENABLED, DISABLED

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

### -macmodefwdmypkt
Allows MAC mode vserver to pick and forward the packets even if it is destined to Citrix ADC owned VIP. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -usemymac
Use Citrix ADC MAC for all outgoing packets. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -proxyarp
Proxies the ARP as Citrix ADC MAC for FreeBSD. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -garpreply
Set/reset REPLY form of GARP . 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -mbfinstlearning
Enable instant learning of MAC changes in MBF mode. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -rstintfonhafo
Enable the reset interface upon HA failover. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -skipproxyingbsdtraffic
Control source parameters (IP and Port) for FreeBSD initiated traffic.
If Enabled, source parameters are retained.
Else proxy the source parameters based on next hop. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -returntoethernetsender
Return to ethernet sender. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -stopmacmoveupdate
Stop Update of server mac change to NAT sessions. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -bridgeagetimeout
Time-out value for the bridge table entries, in seconds.
The new value applies only to the entries that are dynamically learned after the new value is set.
Previously existing bridge table entries expire after the previously configured time-out value.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -usenetprofilebsdtraffic
Control source parameters (IP and Port) for FreeBSD initiated traffic.
If enabled proxy the source parameters based on netprofile source ip.
If netprofile does not have ip configured, then it will continue to use NSIP as earlier. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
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
File Name : Invoke-ADCUnsetL2param
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/l2param
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

