# Invoke-ADCUpdateSubscriberparam

## SYNOPSIS
Update Subscriber configuration Object.

## SYNTAX

```
Invoke-ADCUpdateSubscriberparam [[-Keytype] <String>] [[-Interfacetype] <String>] [[-Idlettl] <Double>]
 [[-Idleaction] <String>] [[-Ipv6prefixlookuplist] <Double[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Subscriber Params resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateSubscriberparam
```

An example how to update subscriberparam configuration Object(s).

## PARAMETERS

### -Keytype
Type of subscriber key type IP or IPANDVLAN.
IPANDVLAN option can be used only when the interfaceType is set to gxOnly. 
Changing the lookup method should result to the subscriber session database being flushed. 
Possible values = IP, IPANDVLAN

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

### -Interfacetype
Subscriber Interface refers to Citrix ADC interaction with control plane protocols, RADIUS and GX. 
Types of subscriber interface: NONE, RadiusOnly, RadiusAndGx, GxOnly. 
NONE: Only static subscribers can be configured. 
RadiusOnly: GX interface is absent.
Subscriber information is obtained through RADIUS Accounting messages. 
RadiusAndGx: Subscriber ID obtained through RADIUS Accounting is used to query PCRF.
Subscriber information is obtained from both RADIUS and PCRF. 
GxOnly: RADIUS interface is absent.
Subscriber information is queried using Subscriber IP or IP+VLAN. 
Possible values = None, RadiusOnly, RadiusAndGx, GxOnly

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

### -Idlettl
q!Idle Timeout, in seconds, after which Citrix ADC will take an idleAction on a subscriber session (refer to 'idleAction' arguement in 'set subscriber param' for more details on idleAction).
Any data-plane or control plane activity updates the idleTimeout on subscriber session.
idleAction could be to 'just delete the session' or 'delete and CCR-T' (if PCRF is configured) or 'do not delete but send a CCR-U'. 
Zero value disables the idle timeout.
!.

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

### -Idleaction
q!Once idleTTL exprires on a subscriber session, Citrix ADC will take an idle action on that session.
idleAction could be chosen from one of these ==\> 
1.
ccrTerminate: (default) send CCR-T to inform PCRF about session termination and delete the session. 
2.
delete: Just delete the subscriber session without informing PCRF. 
3.
ccrUpdate: Do not delete the session and instead send a CCR-U to PCRF requesting for an updated session.
!. 
Possible values = ccrTerminate, delete, ccrUpdate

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

### -Ipv6prefixlookuplist
The ipv6PrefixLookupList should consist of all the ipv6 prefix lengths assigned to the UE's'.

```yaml
Type: Double[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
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
File Name : Invoke-ADCUpdateSubscriberparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/subscriber/subscriberparam/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

