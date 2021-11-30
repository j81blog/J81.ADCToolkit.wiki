# Invoke-ADCUnsetNstcpprofile

## SYNOPSIS
Unset NS configuration Object.

## SYNTAX

```
Invoke-ADCUnsetNstcpprofile [[-Name] <String>] [[-ws] <Boolean>] [[-sack] <Boolean>] [[-wsval] <Boolean>]
 [[-nagle] <Boolean>] [[-ackonpush] <Boolean>] [[-mss] <Boolean>] [[-maxburst] <Boolean>]
 [[-initialcwnd] <Boolean>] [[-delayedack] <Boolean>] [[-oooqsize] <Boolean>] [[-maxpktpermss] <Boolean>]
 [[-pktperretx] <Boolean>] [[-minrto] <Boolean>] [[-slowstartincr] <Boolean>] [[-buffersize] <Boolean>]
 [[-syncookie] <Boolean>] [[-kaprobeupdatelastactivity] <Boolean>] [[-flavor] <Boolean>]
 [[-dynamicreceivebuffering] <Boolean>] [[-ka] <Boolean>] [[-kamaxprobes] <Boolean>]
 [[-kaconnidletime] <Boolean>] [[-kaprobeinterval] <Boolean>] [[-sendbuffsize] <Boolean>] [[-mptcp] <Boolean>]
 [[-establishclientconn] <Boolean>] [[-tcpsegoffload] <Boolean>] [[-rstwindowattenuate] <Boolean>]
 [[-rstmaxack] <Boolean>] [[-spoofsyndrop] <Boolean>] [[-ecn] <Boolean>] [[-mptcpdropdataonpreestsf] <Boolean>]
 [[-mptcpfastopen] <Boolean>] [[-mptcpsessiontimeout] <Boolean>] [[-timestamp] <Boolean>] [[-dsack] <Boolean>]
 [[-ackaggregation] <Boolean>] [[-frto] <Boolean>] [[-maxcwnd] <Boolean>] [[-fack] <Boolean>]
 [[-tcpmode] <Boolean>] [[-tcpfastopen] <Boolean>] [[-hystart] <Boolean>] [[-dupackthresh] <Boolean>]
 [[-burstratecontrol] <Boolean>] [[-tcprate] <Boolean>] [[-rateqmax] <Boolean>]
 [[-drophalfclosedconnontimeout] <Boolean>] [[-dropestconnontimeout] <Boolean>] [[-applyadaptivetcp] <Boolean>]
 [[-clientiptcpoption] <Boolean>] [[-mpcapablecbit] <Boolean>] [[-tcpfastopencookiesize] <Boolean>]
 [[-taillossprobe] <Boolean>] [[-clientiptcpoptionnumber] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for TCP profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetNstcpprofile -name <string>
```

An example how to unset nstcpprofile configuration Object(s).

## PARAMETERS

### -Name
Name for a TCP profile.
Must begin with a letter, number, or the underscore \\(_\\) character.
Other characters allowed, after the first character, are the hyphen \\(-\\), period \\(.\\), hash \\(\#\\), space \\( \\), at \\(@\\), colon \\(:\\), and equal \\(=\\) characters.
The name of a TCP profile cannot be changed after it is created. 
CLI Users: If the name includes one or more spaces, enclose the name in double or single quotation marks \\(for example, "my tcp profile" or 'my tcp profile'\\).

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

### -ws
Enable or disable window scaling. 
Possible values = ENABLED, DISABLED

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

### -sack
Enable or disable Selective ACKnowledgement (SACK). 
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

### -wsval
Factor used to calculate the new window size. 
This argument is needed only when window scaling is enabled.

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

### -nagle
Enable or disable the Nagle algorithm on TCP connections. 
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

### -ackonpush
Send immediate positive acknowledgement (ACK) on receipt of TCP packets with PUSH flag. 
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

### -mss
Maximum number of octets to allow in a TCP data segment.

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

### -maxburst
Maximum number of TCP segments allowed in a burst.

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

### -initialcwnd
Initial maximum upper limit on the number of TCP packets that can be outstanding on the TCP link to the server.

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

### -delayedack
Timeout for TCP delayed ACK, in milliseconds.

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

### -oooqsize
Maximum size of out-of-order packets queue.
A value of 0 means no limit.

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

### -maxpktpermss
Maximum number of TCP packets allowed per maximum segment size (MSS).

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

### -pktperretx
Maximum limit on the number of packets that should be retransmitted on receiving a partial ACK.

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

### -minrto
Minimum retransmission timeout, in milliseconds, specified in 10-millisecond increments (value must yield a whole number if divided by 10).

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

### -slowstartincr
Multiplier that determines the rate at which slow start increases the size of the TCP transmission window after each acknowledgement of successful transmission.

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

### -buffersize
TCP buffering size, in bytes.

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

### -syncookie
Enable or disable the SYNCOOKIE mechanism for TCP handshake with clients.
Disabling SYNCOOKIE prevents SYN attack protection on the Citrix ADC. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -kaprobeupdatelastactivity
Update last activity for the connection after receiving keep-alive (KA) probes. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -flavor
Set TCP congestion control algorithm. 
Possible values = Default, Westwood, BIC, CUBIC, Nile

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dynamicreceivebuffering
Enable or disable dynamic receive buffering.
When enabled, allows the receive buffer to be adjusted dynamically based on memory and network conditions. 
Note: The buffer size argument must be set for dynamic adjustments to take place. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ka
Send periodic TCP keep-alive (KA) probes to check if peer is still up. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -kamaxprobes
Number of keep-alive (KA) probes to be sent when not acknowledged, before assuming the peer to be down.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -kaconnidletime
Duration, in seconds, for the connection to be idle, before sending a keep-alive (KA) probe.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -kaprobeinterval
Time interval, in seconds, before the next keep-alive (KA) probe, if the peer does not respond.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sendbuffsize
TCP Send Buffer Size.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -mptcp
Enable or disable Multipath TCP. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 27
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -establishclientconn
Establishing Client Client connection on First data/ Final-ACK / Automatic. 
Possible values = AUTOMATIC, CONN_ESTABLISHED, ON_FIRST_DATA

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tcpsegoffload
Offload TCP segmentation to the NIC.
If set to AUTOMATIC, TCP segmentation will be offloaded to the NIC, if the NIC supports it. 
Possible values = AUTOMATIC, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -rstwindowattenuate
Enable or disable RST window attenuation to protect against spoofing.
When enabled, will reply with corrective ACK when a sequence number is invalid. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -rstmaxack
Enable or disable acceptance of RST that is out of window yet echoes highest ACK sequence number.
Useful only in proxy mode. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -spoofsyndrop
Enable or disable drop of invalid SYN packets to protect against spoofing.
When disabled, established connections will be reset when a SYN packet is received. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ecn
Enable or disable TCP Explicit Congestion Notification. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 33
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -mptcpdropdataonpreestsf
Enable or disable silently dropping the data on Pre-Established subflow.
When enabled, DSS data packets are dropped silently instead of dropping the connection when data is received on pre established subflow. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 34
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -mptcpfastopen
Enable or disable Multipath TCP fastopen.
When enabled, DSS data packets are accepted before receiving the third ack of SYN handshake. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 35
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -mptcpsessiontimeout
MPTCP session timeout in seconds.
If this value is not set, idle MPTCP sessions are flushed after vserver's client idle timeout.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 36
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -timestamp
Enable or Disable TCP Timestamp option (RFC 1323). 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 37
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dsack
Enable or disable DSACK. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 38
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ackaggregation
Enable or disable ACK Aggregation. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 39
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -frto
Enable or disable FRTO (Forward RTO-Recovery). 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 40
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -maxcwnd
TCP Maximum Congestion Window.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 41
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -fack
Enable or disable FACK (Forward ACK). 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 42
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tcpmode
TCP Optimization modes TRANSPARENT / ENDPOINT. 
Possible values = TRANSPARENT, ENDPOINT

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 43
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tcpfastopen
Enable or disable TCP Fastopen.
When enabled, NS can receive or send Data in SYN or SYN-ACK packets. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 44
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -hystart
Enable or disable CUBIC Hystart. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 45
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dupackthresh
TCP dupack threshold.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 46
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -burstratecontrol
TCP Burst Rate Control DISABLED/FIXED/DYNAMIC.
FIXED requires a TCP rate to be set. 
Possible values = DISABLED, FIXED, DYNAMIC

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 47
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tcprate
TCP connection payload send rate in Kb/s.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 48
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -rateqmax
Maximum connection queue size in bytes, when BurstRateControl is used.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 49
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -drophalfclosedconnontimeout
Silently drop tcp half closed connections on idle timeout. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 50
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dropestconnontimeout
Silently drop tcp established connections on idle timeout. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 51
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -applyadaptivetcp
Apply Adaptive TCP optimizations. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 52
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientiptcpoption
Client IP in TCP options. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 53
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -mpcapablecbit
Set C bit in MP-CAPABLE Syn-Ack sent by Citrix ADC. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 54
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tcpfastopencookiesize
TCP FastOpen Cookie size.
This accepts only even numbers.
Odd number is trimmed down to nearest even number.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 55
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -taillossprobe
TCP tail loss probe optimizations. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 56
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientiptcpoptionnumber
ClientIP TCP Option number.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 57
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
File Name : Invoke-ADCUnsetNstcpprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nstcpprofile
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

