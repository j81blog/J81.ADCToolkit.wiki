# Invoke-ADCAddCrvserver

## SYNOPSIS
Add Cache Redirection configuration Object.

## SYNTAX

```
Invoke-ADCAddCrvserver [-Name] <String> [[-Td] <Double>] [-Servicetype] <String> [[-Ipv46] <String>]
 [[-Port] <Int32>] [[-Ipset] <String>] [[-Range] <Double>] [[-Cachetype] <String>] [[-Redirect] <String>]
 [[-Onpolicymatch] <String>] [[-Redirecturl] <String>] [[-Clttimeout] <Double>] [[-Precedence] <String>]
 [[-Arp] <String>] [[-Ghost] <String>] [[-Map] <String>] [[-Format] <String>] [[-Via] <String>]
 [[-Cachevserver] <String>] [[-Dnsvservername] <String>] [[-Destinationvserver] <String>] [[-Domain] <String>]
 [[-Sopersistencetimeout] <Double>] [[-Sothreshold] <Double>] [[-Reuse] <String>] [[-State] <String>]
 [[-Downstateflush] <String>] [[-Backupvserver] <String>] [[-Disableprimaryondown] <String>]
 [[-L2conn] <String>] [[-Backendssl] <String>] [[-Listenpolicy] <String>] [[-Listenpriority] <Double>]
 [[-Tcpprofilename] <String>] [[-Httpprofilename] <String>] [[-Comment] <String>] [[-Srcipexpr] <String>]
 [[-Originusip] <String>] [[-Useportrange] <String>] [[-Appflowlog] <String>] [[-Netprofile] <String>]
 [[-Icmpvsrresponse] <String>] [[-Rhistate] <String>] [[-Useoriginipportforcache] <String>]
 [[-Tcpprobeport] <Int32>] [[-Probeprotocol] <String>] [[-Probesuccessresponsecode] <String>]
 [[-Probeport] <Int32>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for CR virtual server resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddCrvserver -name <string> -servicetype <string>
```

An example how to add crvserver configuration Object(s).

## PARAMETERS

### -Name
Name for the cache redirection virtual server.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at sign (@), equal sign (=), and hyphen (-) characters.
Can be changed after the cache redirection virtual server is created.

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

### -Td
Integer value that uniquely identifies the traffic domain in which you want to configure the entity.
If you do not specify an ID, the entity becomes part of the default traffic domain, which has an ID of 0.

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

### -Servicetype
Protocol (type of service) handled by the virtual server. 
Possible values = HTTP, SSL, NNTP, HDX

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ipv46
IPv4 or IPv6 address of the cache redirection virtual server.
Usually a public IP address.
Clients send connection requests to this IP address. 
Note: For a transparent cache redirection virtual server, use an asterisk (*) to specify a wildcard virtual server address.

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

### -Port
Port number of the virtual server.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 80
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ipset
The list of IPv4/IPv6 addresses bound to ipset would form a part of listening service on the current cr vserver.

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

### -Range
Number of consecutive IP addresses, starting with the address specified by the IPAddress parameter, to include in a range of addresses assigned to this virtual server.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 1
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cachetype
Mode of operation for the cache redirection virtual server.
Available settings function as follows: 
* TRANSPARENT - Intercept all traffic flowing to the appliance and apply cache redirection policies to determine whether content should be served from the cache or from the origin server. 
* FORWARD - Resolve the hostname of the incoming request, by using a DNS server, and forward requests for non-cacheable content to the resolved origin servers.
Cacheable requests are sent to the configured cache servers. 
* REVERSE - Configure reverse proxy caches for specific origin servers.
Incoming traffic directed to the reverse proxy can either be served from a cache server or be sent to the origin server with or without modification to the URL. 
The default value for cache type is TRANSPARENT if service is HTTP or SSL whereas the default cache type is FORWARD if the service is HDX. 
Possible values = TRANSPARENT, REVERSE, FORWARD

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

### -Redirect
Type of cache server to which to redirect HTTP requests.
Available settings function as follows: 
* CACHE - Direct all requests to the cache. 
* POLICY - Apply the cache redirection policy to determine whether the request should be directed to the cache or to the origin. 
* ORIGIN - Direct all requests to the origin server. 
Possible values = CACHE, POLICY, ORIGIN

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: POLICY
Accept pipeline input: False
Accept wildcard characters: False
```

### -Onpolicymatch
Redirect requests that match the policy to either the cache or the origin server, as specified. 
Note: For this option to work, you must set the cache redirection type to POLICY. 
Possible values = CACHE, ORIGIN

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: ORIGIN
Accept pipeline input: False
Accept wildcard characters: False
```

### -Redirecturl
URL of the server to which to redirect traffic if the cache redirection virtual server configured on the Citrix ADC becomes unavailable.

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

### -Clttimeout
Time-out value, in seconds, after which to terminate an idle client connection.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Precedence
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
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: RULE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Arp
Use ARP to determine the destination MAC address. 
Possible values = ON, OFF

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

### -Ghost
. 
Possible values = ON, OFF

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

### -Map
Obsolete. 
Possible values = ON, OFF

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

### -Format
. 
Possible values = ON, OFF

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

### -Via
Insert a via header in each HTTP request.
In the case of a cache miss, the request is redirected from the cache server to the origin server.
This header indicates whether the request is being sent from a cache server. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: ON
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cachevserver
Name of the default cache virtual server to which to redirect requests (the default target of the cache redirection virtual server).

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

### -Dnsvservername
Name of the DNS virtual server that resolves domain names arriving at the forward proxy virtual server. 
Note: This parameter applies only to forward proxy virtual servers, not reverse or transparent.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Destinationvserver
Destination virtual server for a transparent or forward proxy cache redirection virtual server.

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

### -Domain
Default domain for reverse proxies.
Domains are configured to direct an incoming request from a specified source domain to a specified target domain.
There can be several configured pairs of source and target domains.
You can select one pair to be the default.
If the host header or URL of an incoming request does not include a source domain, this option sends the request to the specified target domain.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sopersistencetimeout
Time-out, in minutes, for spillover persistence.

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

### -Sothreshold
For CONNECTION (or) DYNAMICCONNECTION spillover, the number of connections above which the virtual server enters spillover mode.
For BANDWIDTH spillover, the amount of incoming and outgoing traffic (in Kbps) before spillover.
For HEALTH spillover, the percentage of active services (by weight) below which spillover occurs.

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

### -Reuse
Reuse TCP connections to the origin server across client connections.
Do not set this parameter unless the Service Type parameter is set to HTTP.
If you set this parameter to OFF, the possible settings of the Redirect parameter function as follows: 
* CACHE - TCP connections to the cache servers are not reused. 
* ORIGIN - TCP connections to the origin servers are not reused. 
* POLICY - TCP connections to the origin servers are not reused. 
If you set the Reuse parameter to ON, connections to origin servers and connections to cache servers are reused. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: ON
Accept pipeline input: False
Accept wildcard characters: False
```

### -State
Initial state of the cache redirection virtual server. 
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

### -Downstateflush
Perform delayed cleanup of connections to this virtual server. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Backupvserver
Name of the backup virtual server to which traffic is forwarded if the active server becomes unavailable.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Disableprimaryondown
Continue sending traffic to a backup virtual server even after the primary virtual server comes UP from the DOWN state. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -L2conn
Use L2 parameters, such as MAC, VLAN, and channel to identify a connection. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Backendssl
Decides whether the backend connection made by Citrix ADC to the origin server will be HTTP or SSL.
Applicable only for SSL type CR Forward proxy vserver. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Listenpolicy
String specifying the listen policy for the cache redirection virtual server.
Can be either an in-line expression or the name of a named expression.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 33
Default value: "NONE"
Accept pipeline input: False
Accept wildcard characters: False
```

### -Listenpriority
Priority of the listen policy specified by the Listen Policy parameter.
The lower the number, higher the priority.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 34
Default value: 101
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tcpprofilename
Name of the profile containing TCP configuration information for the cache redirection virtual server.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 35
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Httpprofilename
Name of the profile containing HTTP configuration information for cache redirection virtual server.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 36
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Comment
Comments associated with this virtual server.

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

### -Srcipexpr
Expression used to extract the source IP addresses from the requests originating from the cache.
Can be either an in-line expression or the name of a named expression.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 38
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Originusip
Use the client's IP address as the source IP address in requests sent to the origin server. 
Note: You can enable this parameter to implement fully transparent CR deployment. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 39
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Useportrange
Use a port number from the port range (set by using the set ns param command, or in the Create Virtual Server (Cache Redirection) dialog box) as the source port in the requests sent to the origin server. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 40
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Appflowlog
Enable logging of AppFlow information. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 41
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Netprofile
Name of the network profile containing network configurations for the cache redirection virtual server.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 42
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Icmpvsrresponse
Criterion for responding to PING requests sent to this virtual server.
If ACTIVE, respond only if the virtual server is available.
If PASSIVE, respond even if the virtual server is not available. 
Possible values = PASSIVE, ACTIVE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 43
Default value: PASSIVE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rhistate
A host route is injected according to the setting on the virtual servers 
* If set to PASSIVE on all the virtual servers that share the IP address, the appliance always injects the hostroute. 
* If set to ACTIVE on all the virtual servers that share the IP address, the appliance injects even if one virtual server is UP. 
* If set to ACTIVE on some virtual servers and PASSIVE on the others, the appliance, injects even if one virtual server set to ACTIVE is UP. 
Possible values = PASSIVE, ACTIVE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 44
Default value: PASSIVE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Useoriginipportforcache
Use origin ip/port while forwarding request to the cache.
Change the destination IP, destination port of the request came to CR vserver to Origin IP and Origin Port and forward it to Cache. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 45
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tcpprobeport
Port number for external TCP probe.
NetScaler provides support for external TCP health check of the vserver status over the selected port.
This option is only supported for vservers assigned with an IPAddress or ipset. 
* in CLI is represented as 65535 in NITRO API

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 46
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Probeprotocol
Citrix ADC provides support for external health check of the vserver status.
Select HTTP or TCP probes for healthcheck. 
Possible values = TCP, HTTP

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 47
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Probesuccessresponsecode
HTTP code to return in SUCCESS case.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 48
Default value: "200 OK"
Accept pipeline input: False
Accept wildcard characters: False
```

### -Probeport
Citrix ADC provides support for external health check of the vserver status.
Select port for HTTP/TCP monitring. 
* in CLI is represented as 65535 in NITRO API

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 49
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created crvserver item.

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
File Name : Invoke-ADCAddCrvserver
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cr/crvserver/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

