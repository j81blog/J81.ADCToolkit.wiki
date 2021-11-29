# Invoke-ADCUnsetNsparam

## SYNOPSIS
Unset NS configuration Object.

## SYNTAX

```
Invoke-ADCUnsetNsparam [[-ftpportrange] <Boolean>] [[-crportrange] <Boolean>]
 [[-aftpallowrandomsourceport] <Boolean>] [[-httpport] <Boolean>] [[-maxconn] <Boolean>] [[-maxreq] <Boolean>]
 [[-cip] <Boolean>] [[-cipheader] <Boolean>] [[-cookieversion] <Boolean>] [[-securecookie] <Boolean>]
 [[-pmtumin] <Boolean>] [[-pmtutimeout] <Boolean>] [[-timezone] <Boolean>] [[-grantquotamaxclient] <Boolean>]
 [[-exclusivequotamaxclient] <Boolean>] [[-grantquotaspillover] <Boolean>]
 [[-exclusivequotaspillover] <Boolean>] [[-useproxyport] <Boolean>] [[-internaluserlogin] <Boolean>]
 [[-icaports] <Boolean>] [[-tcpcip] <Boolean>] [[-servicepathingressvlan] <Boolean>]
 [[-secureicaports] <Boolean>] [[-mgmthttpport] <Boolean>] [[-mgmthttpsport] <Boolean>]
 [[-proxyprotocol] <Boolean>] [[-advancedanalyticsstats] <Boolean>] [[-ipttl] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for Citrix ADC parameters resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetNsparam
```

An example how to unset nsparam configuration Object(s).

## PARAMETERS

### -ftpportrange
Minimum and maximum port (port range) that FTP services are allowed to use.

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

### -crportrange
Port range for cache redirection services.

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

### -aftpallowrandomsourceport
Allow the FTP server to come from a random source port for active FTP data connections. 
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

### -httpport
HTTP ports on the web server.
This allows the system to perform connection off-load for any client request that has a destination port matching one of these configured ports.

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

### -maxconn
Maximum number of connections that will be made from the appliance to the web server(s) attached to it.
The value entered here is applied globally to all attached servers.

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

### -maxreq
Maximum number of requests that the system can pass on a particular connection between the appliance and a server attached to it.
Setting this value to 0 allows an unlimited number of requests to be passed.
This value is overridden by the maximum number of requests configured on the individual service.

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

### -cip
Enable or disable the insertion of the actual client IP address into the HTTP header request passed from the client to one, some, or all servers attached to the system.
The passed address can then be accessed through a minor modification to the server. 
* If the CIP header is specified, it will be used as the client IP header. 
* If the CIP header is not specified, the value that has been set will be used as the client IP header. 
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

### -cipheader
Text that will be used as the client IP address header.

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

### -cookieversion
Version of the cookie inserted by the system. 
Possible values = 0, 1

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

### -securecookie
Enable or disable secure flag for persistence cookie. 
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

### -pmtumin
Minimum path MTU value that Citrix ADC will process in the ICMP fragmentation needed message.
If the ICMP message contains a value less than this value, then this value is used instead.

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

### -pmtutimeout
Interval, in minutes, for flushing the PMTU entries.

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

### -timezone
Time zone for the Citrix ADC.
Name of the time zone should be specified as argument.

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

### -grantquotamaxclient
Percentage of shared quota to be granted at a time for maxClient.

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

### -exclusivequotamaxclient
Percentage of maxClient to be given to PEs.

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

### -grantquotaspillover
Percentage of shared quota to be granted at a time for spillover.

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

### -exclusivequotaspillover
Percentage of maximum limit to be given to PEs.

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

### -useproxyport
Enable/Disable use_proxy_port setting. 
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

### -internaluserlogin
Enables/disables the internal user from logging in to the appliance.
Before disabling internal user login, you must have key-based authentication set up on the appliance.
The file name for the key pair must be "ns_comm_key". 
Possible values = ENABLED, DISABLED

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

### -icaports
The ICA ports on the Web server.
This allows the system to perform connection off-load for any 
client request that has a destination port matching one of these configured ports.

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

### -tcpcip
Enable or disable the insertion of the client TCP/IP header in TCP payload passed from the client to one, some, or all servers attached to the system.
The passed address can then be accessed through a minor modification to the server. 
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

### -servicepathingressvlan
VLAN on which the subscriber traffic arrives on the appliance.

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

### -secureicaports
The Secure ICA ports on the Web server.
This allows the system to perform connection off-load for any 
client request that has a destination port matching one of these configured ports.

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

### -mgmthttpport
This allow the configuration of management HTTP port.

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

### -mgmthttpsport
This allows the configuration of management HTTPS port.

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

### -proxyprotocol
Disable/Enable v1 or v2 proxy protocol header for client info insertion. 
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

### -advancedanalyticsstats
Disable/Enable advanace analytics stats. 
Possible values = ENABLED, DISABLED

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

### -ipttl
Set the IP Time to Live (TTL) and Hop Limit value for all outgoing packets from Citrix ADC.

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
File Name : Invoke-ADCUnsetNsparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsparam
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

