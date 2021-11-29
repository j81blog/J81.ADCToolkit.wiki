# Invoke-ADCUpdateNsconfig

## SYNOPSIS
Update NS configuration Object.

## SYNTAX

```
Invoke-ADCUpdateNsconfig [[-Ipaddress] <String>] [[-Netmask] <String>] [[-Nsvlan] <Double>]
 [[-Ifnum] <String[]>] [[-Tagged] <String>] [[-Httpport] <Int32[]>] [[-Maxconn] <Double>] [[-Maxreq] <Double>]
 [[-Cip] <String>] [[-Cipheader] <String>] [[-Cookieversion] <String>] [[-Securecookie] <String>]
 [[-Pmtumin] <Double>] [[-Pmtutimeout] <Double>] [[-Ftpportrange] <String>] [[-Crportrange] <String>]
 [[-Timezone] <String>] [[-Grantquotamaxclient] <Double>] [[-Exclusivequotamaxclient] <Double>]
 [[-Grantquotaspillover] <Double>] [[-Exclusivequotaspillover] <Double>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for system config resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateNsconfig
```

An example how to update nsconfig configuration Object(s).

## PARAMETERS

### -Ipaddress
IP address of the Citrix ADC.
Commonly referred to as NSIP address.
This parameter is mandatory to bring up the appliance.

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

### -Netmask
Netmask corresponding to the IP address.
This parameter is mandatory to bring up the appliance.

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

### -Nsvlan
VLAN (NSVLAN) for the subnet on which the IP address resides.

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

### -Ifnum
Interfaces of the appliances that must be bound to the NSVLAN.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tagged
Specifies that the interfaces will be added as 802.1q tagged interfaces.
Packets sent on these interface on this VLAN will have an additional 4-byte 802.1q tag which identifies the VLAN. 
To use 802.1q tagging, the switch connected to the appliance's interfaces must also be configured for tagging. 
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

### -Httpport
The HTTP ports on the Web server.
This allows the system to perform connection off-load for any client request that has a destination port matching one of these configured ports.

```yaml
Type: Int32[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Maxconn
The maximum number of connections that will be made from the system to the web server(s) attached to it.
The value entered here is applied globally to all attached servers.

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

### -Maxreq
The maximum number of requests that the system can pass on a particular connection between the system and a server attached to it.
Setting this value to 0 allows an unlimited number of requests to be passed.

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

### -Cip
The option to control (enable or disable) the insertion of the actual client IP address into the HTTP header request passed from the client to one, some, or all servers attached to the system. 
The passed address can then be accessed through a minor modification to the server. 
l If cipHeader is specified, it will be used as the client IP header. 
l If it is not specified, then the value that has been set by the set ns config CLI command will be used as the client IP header. 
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

### -Cipheader
The text that will be used as the client IP header.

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

### -Cookieversion
The version of the cookie inserted by system. 
Possible values = 0, 1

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

### -Securecookie
enable/disable secure flag for persistence cookie. 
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

### -Pmtumin
The minimum Path MTU.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Pmtutimeout
The timeout value in minutes.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ftpportrange
Port range configured for FTP services.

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

### -Crportrange
Port range for cache redirection services.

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

### -Timezone
Name of the timezone.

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

### -Grantquotamaxclient
The percentage of shared quota to be granted at a time for maxClient.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Exclusivequotamaxclient
The percentage of maxClient to be given to PEs.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Grantquotaspillover
The percentage of shared quota to be granted at a time for spillover.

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

### -Exclusivequotaspillover
The percentage of max limit to be given to PEs.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: 0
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
File Name : Invoke-ADCUpdateNsconfig
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsconfig/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

