# Invoke-ADCUpdateL2param

## SYNOPSIS
Update Network configuration Object.

## SYNTAX

```
Invoke-ADCUpdateL2param [[-Mbfpeermacupdate] <Double>] [[-Maxbridgecollision] <Double>]
 [[-Bdggrpproxyarp] <String>] [[-Bdgsetting] <String>] [[-Garponvridintf] <String>]
 [[-Macmodefwdmypkt] <String>] [[-Usemymac] <String>] [[-Proxyarp] <String>] [[-Garpreply] <String>]
 [[-Mbfinstlearning] <String>] [[-Rstintfonhafo] <String>] [[-Skipproxyingbsdtraffic] <String>]
 [[-Returntoethernetsender] <String>] [[-Stopmacmoveupdate] <String>] [[-Bridgeagetimeout] <Double>]
 [[-Usenetprofilebsdtraffic] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Layer 2 related parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateL2param
```

An example how to update l2param configuration Object(s).

## PARAMETERS

### -Mbfpeermacupdate
When mbf_instant_learning is enabled, learn any changes in peer's MAC after this time interval, which is in 10ms ticks.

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

### -Maxbridgecollision
Maximum bridge collision for loop detection .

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

### -Bdggrpproxyarp
Set/reset proxy ARP in bridge group deployment. 
Possible values = ENABLED, DISABLED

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

### -Bdgsetting
Bridging settings for C2C behavior.
If enabled, each PE will learn MAC entries independently.
Otherwise, when L2 mode is ON, learned MAC entries on a PE will be broadcasted to all other PEs. 
Possible values = ENABLED, DISABLED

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

### -Garponvridintf
Send GARP messagess on VRID-configured interfaces upon failover . 
Possible values = ENABLED, DISABLED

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

### -Macmodefwdmypkt
Allows MAC mode vserver to pick and forward the packets even if it is destined to Citrix ADC owned VIP. 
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

### -Usemymac
Use Citrix ADC MAC for all outgoing packets. 
Possible values = ENABLED, DISABLED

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

### -Proxyarp
Proxies the ARP as Citrix ADC MAC for FreeBSD. 
Possible values = ENABLED, DISABLED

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

### -Garpreply
Set/reset REPLY form of GARP . 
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

### -Mbfinstlearning
Enable instant learning of MAC changes in MBF mode. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rstintfonhafo
Enable the reset interface upon HA failover. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Skipproxyingbsdtraffic
Control source parameters (IP and Port) for FreeBSD initiated traffic.
If Enabled, source parameters are retained.
Else proxy the source parameters based on next hop. 
Possible values = ENABLED, DISABLED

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

### -Returntoethernetsender
Return to ethernet sender. 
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

### -Stopmacmoveupdate
Stop Update of server mac change to NAT sessions. 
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

### -Bridgeagetimeout
Time-out value for the bridge table entries, in seconds.
The new value applies only to the entries that are dynamically learned after the new value is set.
Previously existing bridge table entries expire after the previously configured time-out value.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Usenetprofilebsdtraffic
Control source parameters (IP and Port) for FreeBSD initiated traffic.
If enabled proxy the source parameters based on netprofile source ip.
If netprofile does not have ip configured, then it will continue to use NSIP as earlier. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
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
File Name : Invoke-ADCUpdateL2param
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/l2param/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

