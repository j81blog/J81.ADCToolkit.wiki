# Invoke-ADCAddNsacl

## SYNOPSIS
Add NS configuration Object.

## SYNTAX

```
Invoke-ADCAddNsacl [-Aclname] <String> [-Aclaction] <String> [[-Td] <Double>] [[-Srcip] <Boolean>]
 [[-Srcipop] <String>] [[-Srcipval] <String>] [[-Srcipdataset] <String>] [[-Srcport] <Boolean>]
 [[-Srcportop] <String>] [[-Srcportval] <String>] [[-Srcportdataset] <String>] [[-Destip] <Boolean>]
 [[-Destipop] <String>] [[-Destipval] <String>] [[-Destipdataset] <String>] [[-Destport] <Boolean>]
 [[-Destportop] <String>] [[-Destportval] <String>] [[-Destportdataset] <String>] [[-Ttl] <Double>]
 [[-Srcmac] <String>] [[-Srcmacmask] <String>] [[-Protocol] <String>] [[-Protocolnumber] <Double>]
 [[-Vlan] <Double>] [[-Vxlan] <Double>] [[-Interface] <String>] [[-Established] <Boolean>]
 [[-Icmptype] <Double>] [[-Icmpcode] <Double>] [[-Priority] <Double>] [[-State] <String>]
 [[-Logstate] <String>] [[-Ratelimit] <Double>] [[-Type] <String>] [[-Dfdhash] <String>] [[-Stateful] <String>]
 [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for ACL entry resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddNsacl -aclname <string> -aclaction <string>
```

An example how to add nsacl configuration Object(s).

## PARAMETERS

### -Aclname
Name for the extended ACL rule.
Must begin with an ASCII alphabetic or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.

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

### -Aclaction
Action to perform on incoming IPv4 packets that match the extended ACL rule. 
Available settings function as follows: 
* ALLOW - The Citrix ADC processes the packet. 
* BRIDGE - The Citrix ADC bridges the packet to the destination without processing it. 
* DENY - The Citrix ADC drops the packet. 
Possible values = BRIDGE, DENY, ALLOW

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

### -Td
Integer value that uniquely identifies the traffic domain in which you want to configure the entity.
If you do not specify an ID, the entity becomes part of the default traffic domain, which has an ID of 0.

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

### -Srcip
IP address or range of IP addresses to match against the source IP address of an incoming IPv4 packet.
In the command line interface, separate the range with a hyphen.
For example: 10.102.29.30-10.102.29.189.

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

### -Srcipop
Either the equals (=) or does not equal (!=) logical operator. 
Possible values = =, !=, EQ, NEQ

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

### -Srcipval
IP address or range of IP addresses to match against the source IP address of an incoming IPv4 packet.
In the command line interface, separate the range with a hyphen.
For example:10.102.29.30-10.102.29.189.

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

### -Srcipdataset
Policy dataset which can have multiple IP ranges bound to it.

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

### -Srcport
Port number or range of port numbers to match against the source port number of an incoming IPv4 packet.
In the command line interface, separate the range with a hyphen.
For example: 40-90.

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

### -Srcportop
Either the equals (=) or does not equal (!=) logical operator. 
Possible values = =, !=, EQ, NEQ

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

### -Srcportval
Port number or range of port numbers to match against the source port number of an incoming IPv4 packet.
In the command line interface, separate the range with a hyphen.
For example: 40-90.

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

### -Srcportdataset
Policy dataset which can have multiple port ranges bound to it.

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

### -Destip
IP address or range of IP addresses to match against the destination IP address of an incoming IPv4 packet.
In the command line interface, separate the range with a hyphen.
For example: 10.102.29.30-10.102.29.189.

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

### -Destipop
Either the equals (=) or does not equal (!=) logical operator. 
Possible values = =, !=, EQ, NEQ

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

### -Destipval
IP address or range of IP addresses to match against the destination IP address of an incoming IPv4 packet.
In the command line interface, separate the range with a hyphen.
For example: 10.102.29.30-10.102.29.189.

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

### -Destipdataset
Policy dataset which can have multiple IP ranges bound to it.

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

### -Destport
Port number or range of port numbers to match against the destination port number of an incoming IPv4 packet.
In the command line interface, separate the range with a hyphen.
For example: 40-90. 
Note: The destination port can be specified only for TCP and UDP protocols.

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

### -Destportop
Either the equals (=) or does not equal (!=) logical operator. 
Possible values = =, !=, EQ, NEQ

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Destportval
Port number or range of port numbers to match against the destination port number of an incoming IPv4 packet.
In the command line interface, separate the range with a hyphen.
For example: 40-90. 
Note: The destination port can be specified only for TCP and UDP protocols.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Destportdataset
Policy dataset which can have multiple port ranges bound to it.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ttl
Number of seconds, in multiples of four, after which the extended ACL rule expires.
If you do not want the extended ACL rule to expire, do not specify a TTL value.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Srcmac
MAC address to match against the source MAC address of an incoming IPv4 packet.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Srcmacmask
Used to define range of Source MAC address.
It takes string of 0 and 1, 0s are for exact match and 1s for wildcard.
For matching first 3 bytes of MAC address, srcMacMask value "000000111111".
.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: "000000000000"
Accept pipeline input: False
Accept wildcard characters: False
```

### -Protocol
Protocol to match against the protocol of an incoming IPv4 packet. 
Possible values = ICMP, IGMP, TCP, EGP, IGP, ARGUS, UDP, RDP, RSVP, EIGRP, L2TP, ISIS, GGP, IPoverIP, ST, CBT, BBN-RCC-M, NVP-II, PUP, EMCON, XNET, CHAOS, MUX, DCN-MEAS, HMP, PRM, XNS-IDP, TRUNK-1, TRUNK-2, LEAF-1, LEAF-2, IRTP, ISO-TP4, NETBLT, MFE-NSP, MERIT-INP, SEP, 3PC, IDPR, XTP, DDP, IDPR-CMTP, TP++, IL, IPv6, SDRP, IPv6-Route, IPv6-Frag, IDRP, GRE, MHRP, BNA, ESP, AH, I-NLSP, SWIPE, NARP, MOBILE, TLSP, SKIP, ICMPV6, IPv6-NoNx, IPv6-Opts, Any-Host-Internal-Protocol, CFTP, Any-Local-Network, SAT-EXPAK, KRYPTOLAN, RVD, IPPC, Any-Distributed-File-System, TFTP, VISA, IPCV, CPNX, CPHB, WSN, PVP, BR-SAT-MO, SUN-ND, WB-MON, WB-EXPAK, ISO-IP, VMTP, SECURE-VM, VINES, TTP, NSFNET-IG, DGP, TCF, OSPFIGP, Sprite-RP, LARP, MTP, AX.25, IPIP, MICP, SCC-SP, ETHERIP, Any-Private-Encryption-Scheme, GMTP, IFMP, PNNI, PIM, ARIS, SCPS, QNX, A/N, IPComp, SNP, Compaq-Pe, IPX-in-IP, VRRP, PGM, Any-0-Hop-Protocol, ENCAP, DDX, IATP, STP, SRP, UTI, SMP, SM, PTP, FIRE, CRTP, CRUDP, SSCOPMCE, IPLT, SPS, PIPE, SCTP, FC, RSVP-E2E-IGNORE, Mobility-Header, UDPLite

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Protocolnumber
Protocol to match against the protocol of an incoming IPv4 packet.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Vlan
ID of the VLAN.
The Citrix ADC applies the ACL rule only to the incoming packets of the specified VLAN.
If you do not specify a VLAN ID, the appliance applies the ACL rule to the incoming packets on all VLANs.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Vxlan
ID of the VXLAN.
The Citrix ADC applies the ACL rule only to the incoming packets of the specified VXLAN.
If you do not specify a VXLAN ID, the appliance applies the ACL rule to the incoming packets on all VXLANs.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 27
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Interface
ID of an interface.
The Citrix ADC applies the ACL rule only to the incoming packets from the specified interface.
If you do not specify any value, the appliance applies the ACL rule to the incoming packets of all interfaces.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Established
Allow only incoming TCP packets that have the ACK or RST bit set, if the action set for the ACL rule is ALLOW and these packets match the other conditions in the ACL rule.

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

### -Icmptype
ICMP Message type to match against the message type of an incoming ICMP packet.
For example, to block DESTINATION UNREACHABLE messages, you must specify 3 as the ICMP type. 
Note: This parameter can be specified only for the ICMP protocol.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Icmpcode
Code of a particular ICMP message type to match against the ICMP code of an incoming ICMP packet.
For example, to block DESTINATION HOST UNREACHABLE messages, specify 3 as the ICMP type and 1 as the ICMP code. 
If you set this parameter, you must set the ICMP Type parameter.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Priority
Priority for the extended ACL rule that determines the order in which it is evaluated relative to the other extended ACL rules.
If you do not specify priorities while creating extended ACL rules, the ACL rules are evaluated in the order in which they are created.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -State
Enable or disable the extended ACL rule.
After you apply the extended ACL rules, the Citrix ADC compares incoming packets against the enabled extended ACL rules. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 33
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Logstate
Enable or disable logging of events related to the extended ACL rule.
The log messages are stored in the configured syslog or auditlog server. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 34
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ratelimit
Maximum number of log messages to be generated per second.
If you set this parameter, you must enable the Log State parameter.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 35
Default value: 100
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
Type of the acl,default will be CLASSIC. 
Available options as follows: 
* CLASSIC - specifies the regular extended acls. 
* DFD - cluster specific acls,specifies hashmethod for steering of the packet in cluster . 
Possible values = CLASSIC, DFD

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 36
Default value: CLASSIC
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dfdhash
Specifies the type hashmethod to be applied, to steer the packet to the FP of the packet. 
Possible values = SIP-SPORT-DIP-DPORT, SIP, DIP, SIP-DIP, SIP-SPORT, DIP-DPORT

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 37
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Stateful
If stateful option is enabled, transparent sessions are created for the traffic hitting this ACL and not hitting any other features like LB, INAT etc.
. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 38
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created nsacl item.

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
File Name : Invoke-ADCAddNsacl
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsacl/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

