# Invoke-ADCAddGslbservice

## SYNOPSIS
Add Global Server Load Balancing configuration Object.

## SYNTAX

```
Invoke-ADCAddGslbservice [-Servicename] <String> [[-Cnameentry] <String>] [[-Ip] <String>]
 [[-Servername] <String>] [[-Servicetype] <String>] [[-Port] <Int32>] [[-Publicip] <String>]
 [[-Publicport] <Int32>] [[-Maxclient] <Double>] [[-Healthmonitor] <String>] [-Sitename] <String>
 [[-State] <String>] [[-Cip] <String>] [[-Cipheader] <String>] [[-Sitepersistence] <String>]
 [[-Cookietimeout] <Double>] [[-Siteprefix] <String>] [[-Clttimeout] <Double>] [[-Svrtimeout] <Double>]
 [[-Maxbandwidth] <Double>] [[-Downstateflush] <String>] [[-Maxaaausers] <Double>] [[-Monthreshold] <Double>]
 [[-Hashid] <Double>] [[-Comment] <String>] [[-Appflowlog] <String>] [[-Naptrreplacement] <String>]
 [[-Naptrorder] <Double>] [[-Naptrservices] <String>] [[-Naptrdomainttl] <Double>]
 [[-Naptrpreference] <Double>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for GSLB service resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddGslbservice -servicename <string> -sitename <string>
```

An example how to add gslbservice configuration Object(s).

## PARAMETERS

### -Servicename
Name for the GSLB service.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Can be changed after the GSLB service is created. 
CLI Users: If the name includes one or more spaces, enclose the name in double or single quotation marks (for example, "my gslbsvc" or 'my gslbsvc').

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

### -Cnameentry
Canonical name of the GSLB service.
Used in CNAME-based GSLB.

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

### -Ip
IP address for the GSLB service.
Should represent a load balancing, content switching, or VPN virtual server on the Citrix ADC, or the IP address of another load balancing device.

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

### -Servername
Name of the server hosting the GSLB service.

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

### -Servicetype
Type of service to create. 
Possible values = HTTP, FTP, TCP, UDP, SSL, SSL_BRIDGE, SSL_TCP, NNTP, ANY, SIP_UDP, SIP_TCP, SIP_SSL, RADIUS, RDP, RTSP, MYSQL, MSSQL, ORACLE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: NSSVC_SERVICE_UNKNOWN
Accept pipeline input: False
Accept wildcard characters: False
```

### -Port
Port on which the load balancing entity represented by this GSLB service listens. 
* in CLI is represented as 65535 in NITRO API

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Publicip
The public IP address that a NAT device translates to the GSLB service's private IP address.
Optional.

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

### -Publicport
The public port associated with the GSLB service's public IP address.
The port is mapped to the service's private port number.
Applicable to the local GSLB service.
Optional.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Maxclient
The maximum number of open connections that the service can support at any given time.
A GSLB service whose connection count reaches the maximum is not considered when a GSLB decision is made, until the connection count drops below the maximum.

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

### -Healthmonitor
Monitor the health of the GSLB service. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: YES
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sitename
Name of the GSLB site to which the service belongs.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 12
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -State
Enable or disable the service. 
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

### -Cip
In the request that is forwarded to the GSLB service, insert a header that stores the client's IP address.
Client IP header insertion is used in connection-proxy based site persistence. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cipheader
Name for the HTTP header that stores the client's IP address.
Used with the Client IP option.
If client IP header insertion is enabled on the service and a name is not specified for the header, the Citrix ADC uses the name specified by the cipHeader parameter in the set ns param command or, in the GUI, the Client IP Header parameter in the Configure HTTP Parameters dialog box.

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

### -Sitepersistence
Use cookie-based site persistence.
Applicable only to HTTP and SSL GSLB services. 
Possible values = ConnectionProxy, HTTPRedirect, NONE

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

### -Cookietimeout
Timeout value, in minutes, for the cookie, when cookie based site persistence is enabled.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Siteprefix
The site's prefix string.
When the service is bound to a GSLB virtual server, a GSLB site domain is generated internally for each bound service-domain pair by concatenating the site prefix of the service and the name of the domain.
If the special string NONE is specified, the site-prefix string is unset.
When implementing HTTP redirect site persistence, the Citrix ADC redirects GSLB requests to GSLB services by using their site domains.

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

### -Clttimeout
Idle time, in seconds, after which a client connection is terminated.
Applicable if connection proxy based site persistence is used.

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

### -Svrtimeout
Idle time, in seconds, after which a server connection is terminated.
Applicable if connection proxy based site persistence is used.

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

### -Maxbandwidth
Integer specifying the maximum bandwidth allowed for the service.
A GSLB service whose bandwidth reaches the maximum is not considered when a GSLB decision is made, until its bandwidth consumption drops below the maximum.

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

### -Downstateflush
Flush all active transactions associated with the GSLB service when its state transitions from UP to DOWN.
Do not enable this option for services that must complete their transactions.
Applicable if connection proxy based site persistence is used. 
Possible values = ENABLED, DISABLED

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

### -Maxaaausers
Maximum number of SSL VPN users that can be logged on concurrently to the VPN virtual server that is represented by this GSLB service.
A GSLB service whose user count reaches the maximum is not considered when a GSLB decision is made, until the count drops below the maximum.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Monthreshold
Monitoring threshold value for the GSLB service.
If the sum of the weights of the monitors that are bound to this GSLB service and are in the UP state is not equal to or greater than this threshold value, the service is marked as DOWN.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Hashid
Unique hash identifier for the GSLB service, used by hash based load balancing methods.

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

### -Comment
Any comments that you might want to associate with the GSLB service.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Appflowlog
Enable logging appflow flow information. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 27
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Naptrreplacement
The replacement domain name for this NAPTR.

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

### -Naptrorder
An integer specifying the order in which the NAPTR records MUST be processed in order to accurately represent the ordered list of Rules.
The ordering is from lowest to highest.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
Default value: 1
Accept pipeline input: False
Accept wildcard characters: False
```

### -Naptrservices
Service Parameters applicable to this delegation path.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Naptrdomainttl
Modify the TTL of the internally created naptr domain.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: 3600
Accept pipeline input: False
Accept wildcard characters: False
```

### -Naptrpreference
An integer specifying the preference of this NAPTR among NAPTR records having same order.
lower the number, higher the preference.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: 1
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created gslbservice item.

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
File Name : Invoke-ADCAddGslbservice
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/gslb/gslbservice/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

