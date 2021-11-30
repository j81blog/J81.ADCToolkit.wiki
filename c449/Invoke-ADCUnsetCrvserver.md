# Invoke-ADCUnsetCrvserver

## SYNOPSIS
Unset Cache Redirection configuration Object.

## SYNTAX

```
Invoke-ADCUnsetCrvserver [[-Name] <String>] [[-cachevserver] <Boolean>] [[-dnsvservername] <Boolean>]
 [[-destinationvserver] <Boolean>] [[-domain] <Boolean>] [[-backupvserver] <Boolean>] [[-clttimeout] <Boolean>]
 [[-redirecturl] <Boolean>] [[-l2conn] <Boolean>] [[-backendssl] <Boolean>] [[-originusip] <Boolean>]
 [[-useportrange] <Boolean>] [[-srcipexpr] <Boolean>] [[-tcpprofilename] <Boolean>]
 [[-httpprofilename] <Boolean>] [[-appflowlog] <Boolean>] [[-netprofile] <Boolean>]
 [[-icmpvsrresponse] <Boolean>] [[-tcpprobeport] <Boolean>] [[-probeprotocol] <Boolean>] [[-ipset] <Boolean>]
 [[-redirect] <Boolean>] [[-onpolicymatch] <Boolean>] [[-precedence] <Boolean>] [[-arp] <Boolean>]
 [[-via] <Boolean>] [[-reuse] <Boolean>] [[-disableprimaryondown] <Boolean>] [[-downstateflush] <Boolean>]
 [[-listenpolicy] <Boolean>] [[-listenpriority] <Boolean>] [[-comment] <Boolean>] [[-rhistate] <Boolean>]
 [[-useoriginipportforcache] <Boolean>] [[-probesuccessresponsecode] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for CR virtual server resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetCrvserver -name <string>
```

An example how to unset crvserver configuration Object(s).

## PARAMETERS

### -Name
Name for the cache redirection virtual server.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at sign (@), equal sign (=), and hyphen (-) characters.
Can be changed after the cache redirection virtual server is created.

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

### -cachevserver
Name of the default cache virtual server to which to redirect requests (the default target of the cache redirection virtual server).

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

### -dnsvservername
Name of the DNS virtual server that resolves domain names arriving at the forward proxy virtual server. 
Note: This parameter applies only to forward proxy virtual servers, not reverse or transparent.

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

### -destinationvserver
Destination virtual server for a transparent or forward proxy cache redirection virtual server.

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

### -domain
Default domain for reverse proxies.
Domains are configured to direct an incoming request from a specified source domain to a specified target domain.
There can be several configured pairs of source and target domains.
You can select one pair to be the default.
If the host header or URL of an incoming request does not include a source domain, this option sends the request to the specified target domain.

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

### -backupvserver
Name of the backup virtual server to which traffic is forwarded if the active server becomes unavailable.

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

### -clttimeout
Time-out value, in seconds, after which to terminate an idle client connection.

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

### -redirecturl
URL of the server to which to redirect traffic if the cache redirection virtual server configured on the Citrix ADC becomes unavailable.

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

### -l2conn
Use L2 parameters, such as MAC, VLAN, and channel to identify a connection. 
Possible values = ON, OFF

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

### -backendssl
Decides whether the backend connection made by Citrix ADC to the origin server will be HTTP or SSL.
Applicable only for SSL type CR Forward proxy vserver. 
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

### -originusip
Use the client's IP address as the source IP address in requests sent to the origin server. 
Note: You can enable this parameter to implement fully transparent CR deployment. 
Possible values = ON, OFF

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

### -useportrange
Use a port number from the port range (set by using the set ns param command, or in the Create Virtual Server (Cache Redirection) dialog box) as the source port in the requests sent to the origin server. 
Possible values = ON, OFF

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

### -srcipexpr
Expression used to extract the source IP addresses from the requests originating from the cache.
Can be either an in-line expression or the name of a named expression.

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

### -tcpprofilename
Name of the profile containing TCP configuration information for the cache redirection virtual server.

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

### -httpprofilename
Name of the profile containing HTTP configuration information for cache redirection virtual server.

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

### -appflowlog
Enable logging of AppFlow information. 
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

### -netprofile
Name of the network profile containing network configurations for the cache redirection virtual server.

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

### -icmpvsrresponse
Criterion for responding to PING requests sent to this virtual server.
If ACTIVE, respond only if the virtual server is available.
If PASSIVE, respond even if the virtual server is not available. 
Possible values = PASSIVE, ACTIVE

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

### -tcpprobeport
Port number for external TCP probe.
NetScaler provides support for external TCP health check of the vserver status over the selected port.
This option is only supported for vservers assigned with an IPAddress or ipset. 
* in CLI is represented as 65535 in NITRO API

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

### -probeprotocol
Citrix ADC provides support for external health check of the vserver status.
Select HTTP or TCP probes for healthcheck. 
Possible values = TCP, HTTP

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

### -ipset
The list of IPv4/IPv6 addresses bound to ipset would form a part of listening service on the current cr vserver.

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

### -redirect
Type of cache server to which to redirect HTTP requests.
Available settings function as follows: 
* CACHE - Direct all requests to the cache. 
* POLICY - Apply the cache redirection policy to determine whether the request should be directed to the cache or to the origin. 
* ORIGIN - Direct all requests to the origin server. 
Possible values = CACHE, POLICY, ORIGIN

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

### -onpolicymatch
Redirect requests that match the policy to either the cache or the origin server, as specified. 
Note: For this option to work, you must set the cache redirection type to POLICY. 
Possible values = CACHE, ORIGIN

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

### -precedence
Type of policy (URL or RULE) that takes precedence on the cache redirection virtual server.
Applies only to cache redirection virtual servers that have both URL and RULE based policies.
If you specify URL, URL based policies are applied first, in the following order: 
1.
Domain and exact URL 
2.
Domain, prefix and suffix 
3.
Domain and suffix 
4.
Domain and prefix 
5.
Domain only 
6.
Exact URL 
7.
Prefix and suffix 
8.
Suffix only 
9.
Prefix only 
10.
Default 
If you specify RULE, the rule based policies are applied before URL based policies are applied. 
Possible values = RULE, URL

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

### -arp
Use ARP to determine the destination MAC address. 
Possible values = ON, OFF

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

### -via
Insert a via header in each HTTP request.
In the case of a cache miss, the request is redirected from the cache server to the origin server.
This header indicates whether the request is being sent from a cache server. 
Possible values = ON, OFF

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

### -reuse
Reuse TCP connections to the origin server across client connections.
Do not set this parameter unless the Service Type parameter is set to HTTP.
If you set this parameter to OFF, the possible settings of the Redirect parameter function as follows: 
* CACHE - TCP connections to the cache servers are not reused. 
* ORIGIN - TCP connections to the origin servers are not reused. 
* POLICY - TCP connections to the origin servers are not reused. 
If you set the Reuse parameter to ON, connections to origin servers and connections to cache servers are reused. 
Possible values = ON, OFF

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

### -disableprimaryondown
Continue sending traffic to a backup virtual server even after the primary virtual server comes UP from the DOWN state. 
Possible values = ENABLED, DISABLED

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

### -downstateflush
Perform delayed cleanup of connections to this virtual server. 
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

### -listenpolicy
String specifying the listen policy for the cache redirection virtual server.
Can be either an in-line expression or the name of a named expression.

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

### -listenpriority
Priority of the listen policy specified by the Listen Policy parameter.
The lower the number, higher the priority.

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

### -comment
Comments associated with this virtual server.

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

### -rhistate
A host route is injected according to the setting on the virtual servers 
* If set to PASSIVE on all the virtual servers that share the IP address, the appliance always injects the hostroute. 
* If set to ACTIVE on all the virtual servers that share the IP address, the appliance injects even if one virtual server is UP. 
* If set to ACTIVE on some virtual servers and PASSIVE on the others, the appliance, injects even if one virtual server set to ACTIVE is UP. 
Possible values = PASSIVE, ACTIVE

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

### -useoriginipportforcache
Use origin ip/port while forwarding request to the cache.
Change the destination IP, destination port of the request came to CR vserver to Origin IP and Origin Port and forward it to Cache. 
Possible values = YES, NO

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

### -probesuccessresponsecode
HTTP code to return in SUCCESS case.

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
File Name : Invoke-ADCUnsetCrvserver
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cr/crvserver
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

