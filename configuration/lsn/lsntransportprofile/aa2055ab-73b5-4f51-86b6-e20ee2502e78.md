# Invoke-ADCAddLsntransportprofile

## SYNOPSIS
Add Lsn configuration Object.

## SYNTAX

```
Invoke-ADCAddLsntransportprofile [-Transportprofilename] <String> [-Transportprotocol] <String>
 [[-Sessiontimeout] <Double>] [[-Finrsttimeout] <Double>] [[-Stuntimeout] <Double>]
 [[-Synidletimeout] <Double>] [[-Portquota] <Double>] [[-Sessionquota] <Double>]
 [[-Groupsessionlimit] <Double>] [[-Portpreserveparity] <String>] [[-Portpreserverange] <String>]
 [[-Syncheck] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for LSN Transport Profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddLsntransportprofile -transportprofilename <string> -transportprotocol <string>
```

An example how to add lsntransportprofile configuration Object(s).

## PARAMETERS

### -Transportprofilename
Name for the LSN transport profile.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the LSN transport profile is created.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Transportprotocol
Protocol for which to set the LSN transport profile parameters. 
Possible values = TCP, UDP, ICMP

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sessiontimeout
Timeout, in seconds, for an idle LSN session.
If an LSN session is idle for a time that exceeds this value, the Citrix ADC removes the session. 
This timeout does not apply for a TCP LSN session when a FIN or RST message is received from either of the endpoints.
.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 120
Accept pipeline input: False
Accept wildcard characters: False
```

### -Finrsttimeout
Timeout, in seconds, for a TCP LSN session after a FIN or RST message is received from one of the endpoints. 
If a TCP LSN session is idle (after the Citrix ADC receives a FIN or RST message) for a time that exceeds this value, the Citrix ADC ADC removes the session. 
Since the LSN feature of the Citrix ADC does not maintain state information of any TCP LSN sessions, this timeout accommodates the transmission of the FIN or RST, and ACK messages from the other endpoint so that both endpoints can properly close the connection.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 30
Accept pipeline input: False
Accept wildcard characters: False
```

### -Stuntimeout
STUN protocol timeout.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 600
Accept pipeline input: False
Accept wildcard characters: False
```

### -Synidletimeout
SYN Idle timeout.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 60
Accept pipeline input: False
Accept wildcard characters: False
```

### -Portquota
Maximum number of LSN NAT ports to be used at a time by each subscriber for the specified protocol.
For example, each subscriber can be limited to a maximum of 500 TCP NAT ports.
When the LSN NAT mappings for a subscriber reach the limit, the Citrix ADC does not allocate additional NAT ports for that subscriber.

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

### -Sessionquota
Maximum number of concurrent LSN sessions allowed for each subscriber for the specified protocol. 
When the number of LSN sessions reaches the limit for a subscriber, the Citrix ADC does not allow the subscriber to open additional sessions.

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

### -Groupsessionlimit
Maximum number of concurrent LSN sessions(for the specified protocol) allowed for all subscriber of a group to which this profile has bound.
This limit will get split across the Citrix ADCs packet engines and rounded down.
When the number of LSN sessions reaches the limit for a group in packet engine, the Citrix ADC does not allow the subscriber of that group to open additional sessions through that packet engine.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Portpreserveparity
Enable port parity between a subscriber port and its mapped LSN NAT port.
For example, if a subscriber initiates a connection from an odd numbered port, the Citrix ADC allocates an odd numbered LSN NAT port for this connection. 
You must set this parameter for proper functioning of protocols that require the source port to be even or odd numbered, for example, in peer-to-peer applications that use RTP or RTCP protocol. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Portpreserverange
If a subscriber initiates a connection from a well-known port (0-1023), allocate a NAT port from the well-known port range (0-1023) for this connection.
For example, if a subscriber initiates a connection from port 80, the Citrix ADC can allocate port 100 as the NAT port for this connection. 
This parameter applies to dynamic NAT without port block allocation.
It also applies to Deterministic NAT if the range of ports allocated includes well-known ports. 
When all the well-known ports of all the available NAT IP addresses are used in different subscriber's connections (LSN sessions), and a subscriber initiates a connection from a well-known port, the Citrix ADC drops this connection. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Syncheck
Silently drop any non-SYN packets for connections for which there is no LSN-NAT session present on the Citrix ADC. 
If you disable this parameter, the Citrix ADC accepts any non-SYN packets and creates a new LSN session entry for this connection. 
Following are some reasons for the Citrix ADC to receive such packets: 
* LSN session for a connection existed but the Citrix ADC removed this session because the LSN session was idle for a time that exceeded the configured session timeout. 
* Such packets can be a part of a DoS attack. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created lsntransportprofile item.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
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
File Name : Invoke-ADCAddLsntransportprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsntransportprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

