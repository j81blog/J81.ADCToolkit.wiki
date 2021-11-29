# Invoke-ADCUnsetNsconfig

## SYNOPSIS
Unset NS configuration Object.

## SYNTAX

```
Invoke-ADCUnsetNsconfig [[-nsvlan] <Boolean>] [[-ftpportrange] <Boolean>] [[-crportrange] <Boolean>]
 [[-timezone] <Boolean>] [[-ipaddress] <Boolean>] [[-netmask] <Boolean>] [[-ifnum] <Boolean>]
 [[-tagged] <Boolean>] [[-httpport] <Boolean>] [[-maxconn] <Boolean>] [[-maxreq] <Boolean>] [[-cip] <Boolean>]
 [[-cipheader] <Boolean>] [[-cookieversion] <Boolean>] [[-securecookie] <Boolean>] [[-pmtumin] <Boolean>]
 [[-pmtutimeout] <Boolean>] [[-grantquotamaxclient] <Boolean>] [[-exclusivequotamaxclient] <Boolean>]
 [[-grantquotaspillover] <Boolean>] [[-exclusivequotaspillover] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for system config resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetNsconfig
```

An example how to unset nsconfig configuration Object(s).

## PARAMETERS

### -nsvlan
VLAN (NSVLAN) for the subnet on which the IP address resides.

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

### -ftpportrange
Port range configured for FTP services.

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

### -crportrange
Port range for cache redirection services.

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

### -timezone
Name of the timezone.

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

### -ipaddress
IP address of the Citrix ADC.
Commonly referred to as NSIP address.
This parameter is mandatory to bring up the appliance.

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

### -netmask
Netmask corresponding to the IP address.
This parameter is mandatory to bring up the appliance.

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

### -ifnum
Interfaces of the appliances that must be bound to the NSVLAN.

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

### -tagged
Specifies that the interfaces will be added as 802.1q tagged interfaces.
Packets sent on these interface on this VLAN will have an additional 4-byte 802.1q tag which identifies the VLAN. 
To use 802.1q tagging, the switch connected to the appliance's interfaces must also be configured for tagging. 
Possible values = YES, NO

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

### -httpport
The HTTP ports on the Web server.
This allows the system to perform connection off-load for any client request that has a destination port matching one of these configured ports.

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

### -maxconn
The maximum number of connections that will be made from the system to the web server(s) attached to it.
The value entered here is applied globally to all attached servers.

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

### -maxreq
The maximum number of requests that the system can pass on a particular connection between the system and a server attached to it.
Setting this value to 0 allows an unlimited number of requests to be passed.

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

### -cip
The option to control (enable or disable) the insertion of the actual client IP address into the HTTP header request passed from the client to one, some, or all servers attached to the system. 
The passed address can then be accessed through a minor modification to the server. 
l If cipHeader is specified, it will be used as the client IP header. 
l If it is not specified, then the value that has been set by the set ns config CLI command will be used as the client IP header. 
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

### -cipheader
The text that will be used as the client IP header.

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

### -cookieversion
The version of the cookie inserted by system. 
Possible values = 0, 1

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

### -securecookie
enable/disable secure flag for persistence cookie. 
Possible values = ENABLED, DISABLED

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

### -pmtumin
The minimum Path MTU.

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

### -pmtutimeout
The timeout value in minutes.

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

### -grantquotamaxclient
The percentage of shared quota to be granted at a time for maxClient.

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

### -exclusivequotamaxclient
The percentage of maxClient to be given to PEs.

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

### -grantquotaspillover
The percentage of shared quota to be granted at a time for spillover.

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

### -exclusivequotaspillover
The percentage of max limit to be given to PEs.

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
File Name : Invoke-ADCUnsetNsconfig
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsconfig
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

