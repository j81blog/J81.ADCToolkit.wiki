# Invoke-ADCUnsetLbvserver

## SYNOPSIS
Unset Load Balancing configuration Object.

## SYNTAX

```
Invoke-ADCUnsetLbvserver [[-Name] <String>] [[-backupvserver] <Boolean>] [[-clttimeout] <Boolean>]
 [[-redirurl] <Boolean>] [[-redirurlflags] <Boolean>] [[-authn401] <Boolean>] [[-authentication] <Boolean>]
 [[-authenticationhost] <Boolean>] [[-authnvsname] <Boolean>] [[-pushvserver] <Boolean>]
 [[-pushlabel] <Boolean>] [[-tcpprofilename] <Boolean>] [[-httpprofilename] <Boolean>]
 [[-dbprofilename] <Boolean>] [[-rule] <Boolean>] [[-sothreshold] <Boolean>] [[-l2conn] <Boolean>]
 [[-mysqlprotocolversion] <Boolean>] [[-mysqlserverversion] <Boolean>] [[-mysqlcharacterset] <Boolean>]
 [[-mysqlservercapabilities] <Boolean>] [[-appflowlog] <Boolean>] [[-netprofile] <Boolean>]
 [[-icmpvsrresponse] <Boolean>] [[-skippersistency] <Boolean>] [[-minautoscalemembers] <Boolean>]
 [[-maxautoscalemembers] <Boolean>] [[-authnprofile] <Boolean>] [[-macmoderetainvlan] <Boolean>]
 [[-dbslb] <Boolean>] [[-dnsprofilename] <Boolean>] [[-lbprofilename] <Boolean>]
 [[-redirectfromport] <Boolean>] [[-httpsredirecturl] <Boolean>] [[-adfsproxyprofile] <Boolean>]
 [[-tcpprobeport] <Boolean>] [[-quicprofilename] <Boolean>] [[-quicbridgeprofilename] <Boolean>]
 [[-probeprotocol] <Boolean>] [[-ipset] <Boolean>] [[-servicename] <Boolean>] [[-persistencetype] <Boolean>]
 [[-timeout] <Boolean>] [[-persistencebackup] <Boolean>] [[-backuppersistencetimeout] <Boolean>]
 [[-lbmethod] <Boolean>] [[-hashlength] <Boolean>] [[-netmask] <Boolean>] [[-v6netmasklen] <Boolean>]
 [[-backuplbmethod] <Boolean>] [[-cookiename] <Boolean>] [[-resrule] <Boolean>] [[-persistmask] <Boolean>]
 [[-v6persistmasklen] <Boolean>] [[-rtspnat] <Boolean>] [[-m] <Boolean>] [[-tosid] <Boolean>]
 [[-datalength] <Boolean>] [[-dataoffset] <Boolean>] [[-sessionless] <Boolean>] [[-trofspersistence] <Boolean>]
 [[-connfailover] <Boolean>] [[-cacheable] <Boolean>] [[-somethod] <Boolean>] [[-sopersistence] <Boolean>]
 [[-sopersistencetimeout] <Boolean>] [[-healththreshold] <Boolean>] [[-sobackupaction] <Boolean>]
 [[-redirectportrewrite] <Boolean>] [[-downstateflush] <Boolean>] [[-insertvserveripport] <Boolean>]
 [[-vipheader] <Boolean>] [[-disableprimaryondown] <Boolean>] [[-push] <Boolean>]
 [[-pushmulticlients] <Boolean>] [[-listenpolicy] <Boolean>] [[-listenpriority] <Boolean>]
 [[-comment] <Boolean>] [[-oracleserverversion] <Boolean>] [[-mssqlserverversion] <Boolean>]
 [[-rhistate] <Boolean>] [[-newservicerequest] <Boolean>] [[-newservicerequestunit] <Boolean>]
 [[-newservicerequestincrementinterval] <Boolean>] [[-persistavpno] <Boolean>]
 [[-recursionavailable] <Boolean>] [[-retainconnectionsoncluster] <Boolean>]
 [[-probesuccessresponsecode] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Load Balancing Virtual Server resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetLbvserver -name <string>
```

An example how to unset lbvserver configuration Object(s).

## PARAMETERS

### -Name
Name for the virtual server.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at sign (@), equal sign (=), and hyphen (-) characters.
Can be changed after the virtual server is created. 
CLI Users: If the name includes one or more spaces, enclose the name in double or single quotation marks (for example, "my vserver" or 'my vserver').
.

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

### -backupvserver
Name of the backup virtual server to which to forward requests if the primary virtual server goes DOWN or reaches its spillover threshold.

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

### -clttimeout
Idle time, in seconds, after which a client connection is terminated.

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

### -redirurl
URL to which to redirect traffic if the virtual server becomes unavailable. 
WARNING!
Make sure that the domain in the URL does not match the domain specified for a content switching policy.
If it does, requests are continuously redirected to the unavailable virtual server.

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

### -redirurlflags
The redirect URL to be unset.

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

### -authn401
Enable or disable user authentication with HTTP 401 responses. 
Possible values = ON, OFF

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

### -authentication
Enable or disable user authentication. 
Possible values = ON, OFF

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

### -authenticationhost
Fully qualified domain name (FQDN) of the authentication virtual server to which the user must be redirected for authentication.
Make sure that the Authentication parameter is set to ENABLED.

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

### -authnvsname
Name of an authentication virtual server with which to authenticate users.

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

### -pushvserver
Name of the load balancing virtual server, of type PUSH or SSL_PUSH, to which the server pushes updates received on the load balancing virtual server that you are configuring.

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

### -pushlabel
Expression for extracting a label from the server's response.
Can be either an expression or the name of a named expression.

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

### -tcpprofilename
Name of the TCP profile whose settings are to be applied to the virtual server.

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

### -httpprofilename
Name of the HTTP profile whose settings are to be applied to the virtual server.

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

### -dbprofilename
Name of the DB profile whose settings are to be applied to the virtual server.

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

### -rule
Expression, or name of a named expression, against which traffic is evaluated. 
The following requirements apply only to the Citrix ADC CLI: 
* If the expression includes one or more spaces, enclose the entire expression in double quotation marks. 
* If the expression itself includes double quotation marks, escape the quotations by using the \ character. 
* Alternatively, you can use single quotation marks to enclose the rule, in which case you do not have to escape the double quotation marks.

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

### -sothreshold
Threshold at which spillover occurs.
Specify an integer for the CONNECTION spillover method, a bandwidth value in kilobits per second for the BANDWIDTH method (do not enter the units), or a percentage for the HEALTH method (do not enter the percentage symbol).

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

### -l2conn
Use Layer 2 parameters (channel number, MAC address, and VLAN ID) in addition to the 4-tuple (\<source IP\>:\<source port\>::\<destination IP\>:\<destination port\>) that is used to identify a connection.
Allows multiple TCP and non-TCP connections with the same 4-tuple to co-exist on the Citrix ADC. 
Possible values = ON, OFF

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

### -mysqlprotocolversion
MySQL protocol version that the virtual server advertises to clients.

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

### -mysqlserverversion
MySQL server version string that the virtual server advertises to clients.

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

### -mysqlcharacterset
Character set that the virtual server advertises to clients.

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

### -mysqlservercapabilities
Server capabilities that the virtual server advertises to clients.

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

### -appflowlog
Apply AppFlow logging to the virtual server. 
Possible values = ENABLED, DISABLED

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

### -netprofile
Name of the network profile to associate with the virtual server.
If you set this parameter, the virtual server uses only the IP addresses in the network profile as source IP addresses when initiating connections with servers.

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

### -icmpvsrresponse
How the Citrix ADC responds to ping requests received for an IP address that is common to one or more virtual servers.
Available settings function as follows: 
* If set to PASSIVE on all the virtual servers that share the IP address, the appliance always responds to the ping requests. 
* If set to ACTIVE on all the virtual servers that share the IP address, the appliance responds to the ping requests if at least one of the virtual servers is UP.
Otherwise, the appliance does not respond. 
* If set to ACTIVE on some virtual servers and PASSIVE on the others, the appliance responds if at least one virtual server with the ACTIVE setting is UP.
Otherwise, the appliance does not respond. 
Note: This parameter is available at the virtual server level.
A similar parameter, ICMP Response, is available at the IP address level, for IPv4 addresses of type VIP.
To set that parameter, use the add ip command in the CLI or the Create IP dialog box in the GUI. 
Possible values = PASSIVE, ACTIVE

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

### -skippersistency
This argument decides the behavior incase the service which is selected from an existing persistence session has reached threshold. 
Possible values = Bypass, ReLb, None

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

### -minautoscalemembers
Minimum number of members expected to be present when vserver is used in Autoscale.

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

### -maxautoscalemembers
Maximum number of members expected to be present when vserver is used in Autoscale.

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

### -authnprofile
Name of the authentication profile to be used when authentication is turned on.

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

### -macmoderetainvlan
This option is used to retain vlan information of incoming packet when macmode is enabled. 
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

### -dbslb
Enable database specific load balancing for MySQL and MSSQL service types. 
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

### -dnsprofilename
Name of the DNS profile to be associated with the VServer.
DNS profile properties will be applied to the transactions processed by a VServer.
This parameter is valid only for DNS and DNS-TCP VServers.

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

### -lbprofilename
Name of the LB profile which is associated to the vserver.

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

### -redirectfromport
Port number for the virtual server, from which we absorb the traffic for http redirect. 
* in CLI is represented as 65535 in NITRO API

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

### -httpsredirecturl
URL to which all HTTP traffic received on the port specified in the -redirectFromPort parameter is redirected.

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

### -adfsproxyprofile
Name of the adfsProxy profile to be used to support ADFSPIP protocol for ADFS servers.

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
Position: 37
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -quicprofilename
Name of QUIC profile which will be attached to the VServer.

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

### -quicbridgeprofilename
Name of the QUIC Bridge profile whose settings are to be applied to the virtual server.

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

### -probeprotocol
Citrix ADC provides support for external health check of the vserver status.
Select HTTP or TCP probes for healthcheck. 
Possible values = TCP, HTTP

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

### -ipset
The list of IPv4/IPv6 addresses bound to ipset would form a part of listening service on the current lb vserver.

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

### -servicename
Service to bind to the virtual server.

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

### -persistencetype
Type of persistence for the virtual server.
Available settings function as follows: 
* SOURCEIP - Connections from the same client IP address belong to the same persistence session. 
* COOKIEINSERT - Connections that have the same HTTP Cookie, inserted by a Set-Cookie directive from a server, belong to the same persistence session. 
* SSLSESSION - Connections that have the same SSL Session ID belong to the same persistence session. 
* CUSTOMSERVERID - Connections with the same server ID form part of the same session.
For this persistence type, set the Server ID (CustomServerID) parameter for each service and configure the Rule parameter to identify the server ID in a request. 
* RULE - All connections that match a user defined rule belong to the same persistence session. 
* URLPASSIVE - Requests that have the same server ID in the URL query belong to the same persistence session.
The server ID is the hexadecimal representation of the IP address and port of the service to which the request must be forwarded.
This persistence type requires a rule to identify the server ID in the request. 
* DESTIP - Connections to the same destination IP address belong to the same persistence session. 
* SRCIPDESTIP - Connections that have the same source IP address and destination IP address belong to the same persistence session. 
* CALLID - Connections that have the same CALL-ID SIP header belong to the same persistence session. 
* RTSPSID - Connections that have the same RTSP Session ID belong to the same persistence session. 
* FIXSESSION - Connections that have the same SenderCompID and TargetCompID values belong to the same persistence session. 
* USERSESSION - Persistence session is created based on the persistence parameter value provided from an extension. 
Possible values = SOURCEIP, COOKIEINSERT, SSLSESSION, RULE, URLPASSIVE, CUSTOMSERVERID, DESTIP, SRCIPDESTIP, CALLID, RTSPSID, DIAMETER, FIXSESSION, USERSESSION, NONE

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

### -timeout
Time period for which a persistence session is in effect.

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

### -persistencebackup
Backup persistence type for the virtual server.
Becomes operational if the primary persistence mechanism fails. 
Possible values = SOURCEIP, NONE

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

### -backuppersistencetimeout
Time period for which backup persistence is in effect.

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

### -lbmethod
Load balancing method.
The available settings function as follows: 
* ROUNDROBIN - Distribute requests in rotation, regardless of the load.
Weights can be assigned to services to enforce weighted round robin distribution. 
* LEASTCONNECTION (default) - Select the service with the fewest connections. 
* LEASTRESPONSETIME - Select the service with the lowest average response time. 
* LEASTBANDWIDTH - Select the service currently handling the least traffic. 
* LEASTPACKETS - Select the service currently serving the lowest number of packets per second. 
* CUSTOMLOAD - Base service selection on the SNMP metrics obtained by custom load monitors. 
* LRTM - Select the service with the lowest response time.
Response times are learned through monitoring probes.
This method also takes the number of active connections into account. 
Also available are a number of hashing methods, in which the appliance extracts a predetermined portion of the request, creates a hash of the portion, and then checks whether any previous requests had the same hash value.
If it finds a match, it forwards the request to the service that served those previous requests.
Following are the hashing methods: 
* URLHASH - Create a hash of the request URL (or part of the URL). 
* DOMAINHASH - Create a hash of the domain name in the request (or part of the domain name).
The domain name is taken from either the URL or the Host header.
If the domain name appears in both locations, the URL is preferred.
If the request does not contain a domain name, the load balancing method defaults to LEASTCONNECTION. 
* DESTINATIONIPHASH - Create a hash of the destination IP address in the IP header. 
* SOURCEIPHASH - Create a hash of the source IP address in the IP header. 
* TOKEN - Extract a token from the request, create a hash of the token, and then select the service to which any previous requests with the same token hash value were sent. 
* SRCIPDESTIPHASH - Create a hash of the string obtained by concatenating the source IP address and destination IP address in the IP header. 
* SRCIPSRCPORTHASH - Create a hash of the source IP address and source port in the IP header. 
* CALLIDHASH - Create a hash of the SIP Call-ID header. 
* USER_TOKEN - Same as TOKEN LB method but token needs to be provided from an extension. 
Possible values = ROUNDROBIN, LEASTCONNECTION, LEASTRESPONSETIME, URLHASH, DOMAINHASH, DESTINATIONIPHASH, SOURCEIPHASH, SRCIPDESTIPHASH, LEASTBANDWIDTH, LEASTPACKETS, TOKEN, SRCIPSRCPORTHASH, LRTM, CALLIDHASH, CUSTOMLOAD, LEASTREQUEST, AUDITLOGHASH, STATICPROXIMITY, USER_TOKEN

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

### -hashlength
Number of bytes to consider for the hash value used in the URLHASH and DOMAINHASH load balancing methods.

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

### -netmask
IPv4 subnet mask to apply to the destination IP address or source IP address when the load balancing method is DESTINATIONIPHASH or SOURCEIPHASH.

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

### -v6netmasklen
Number of bits to consider in an IPv6 destination or source IP address, for creating the hash that is required by the DESTINATIONIPHASH and SOURCEIPHASH load balancing methods.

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

### -backuplbmethod
Backup load balancing method.
Becomes operational if the primary load balancing me 
thod fails or cannot be used. 
Valid only if the primary method is based on static proximity. 
Possible values = ROUNDROBIN, LEASTCONNECTION, LEASTRESPONSETIME, SOURCEIPHASH, LEASTBANDWIDTH, LEASTPACKETS, CUSTOMLOAD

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

### -cookiename
Use this parameter to specify the cookie name for COOKIE peristence type.
It specifies the name of cookie with a maximum of 32 characters.
If not specified, cookie name is internally generated.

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

### -resrule
Expression specifying which part of a server's response to use for creating rule based persistence sessions (persistence type RULE).
Can be either an expression or the name of a named expression. 
Example: 
HTTP.RES.HEADER("setcookie").VALUE(0).TYPECAST_NVLIST_T('=',';').VALUE("server1").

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

### -persistmask
Persistence mask for IP based persistence types, for IPv4 virtual servers.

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

### -v6persistmasklen
Persistence mask for IP based persistence types, for IPv6 virtual servers.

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

### -rtspnat
Use network address translation (NAT) for RTSP data connections. 
Possible values = ON, OFF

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

### -m
Redirection mode for load balancing.
Available settings function as follows: 
* IP - Before forwarding a request to a server, change the destination IP address to the server's IP address. 
* MAC - Before forwarding a request to a server, change the destination MAC address to the server's MAC address.
The destination IP address is not changed.
MAC-based redirection mode is used mostly in firewall load balancing deployments. 
* IPTUNNEL - Perform IP-in-IP encapsulation for client IP packets.
In the outer IP headers, set the destination IP address to the IP address of the server and the source IP address to the subnet IP (SNIP).
The client IP packets are not modified.
Applicable to both IPv4 and IPv6 packets. 
* TOS - Encode the virtual server's TOS ID in the TOS field of the IP header. 
You can use either the IPTUNNEL or the TOS option to implement Direct Server Return (DSR). 
Possible values = IP, MAC, IPTUNNEL, TOS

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

### -tosid
TOS ID of the virtual server.
Applicable only when the load balancing redirection mode is set to TOS.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 58
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -datalength
Length of the token to be extracted from the data segment of an incoming packet, for use in the token method of load balancing.
The length of the token, specified in bytes, must not be greater than 24 KB.
Applicable to virtual servers of type TCP.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 59
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dataoffset
Offset to be considered when extracting a token from the TCP payload.
Applicable to virtual servers, of type TCP, using the token method of load balancing.
Must be within the first 24 KB of the TCP payload.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 60
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sessionless
Perform load balancing on a per-packet basis, without establishing sessions.
Recommended for load balancing of intrusion detection system (IDS) servers and scenarios involving direct server return (DSR), where session information is unnecessary. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 61
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -trofspersistence
When value is ENABLED, Trofs persistence is honored.
When value is DISABLED, Trofs persistence is not honored. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 62
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -connfailover
Mode in which the connection failover feature must operate for the virtual server.
After a failover, established TCP connections and UDP packet flows are kept active and resumed on the secondary appliance.
Clients remain connected to the same servers.
Available settings function as follows: 
* STATEFUL - The primary appliance shares state information with the secondary appliance, in real time, resulting in some runtime processing overhead. 
* STATELESS - State information is not shared, and the new primary appliance tries to re-create the packet flow on the basis of the information contained in the packets it receives. 
* DISABLED - Connection failover does not occur. 
Possible values = DISABLED, STATEFUL, STATELESS

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 63
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -cacheable
Route cacheable requests to a cache redirection virtual server.
The load balancing virtual server can forward requests only to a transparent cache redirection virtual server that has an IP address and port combination of *:80, so such a cache redirection virtual server must be configured on the appliance. 
Possible values = YES, NO

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 64
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -somethod
Type of threshold that, when exceeded, triggers spillover.
Available settings function as follows: 
* CONNECTION - Spillover occurs when the number of client connections exceeds the threshold. 
* DYNAMICCONNECTION - Spillover occurs when the number of client connections at the virtual server exceeds the sum of the maximum client (Max Clients) settings for bound services.
Do not specify a spillover threshold for this setting, because the threshold is implied by the Max Clients settings of bound services. 
* BANDWIDTH - Spillover occurs when the bandwidth consumed by the virtual server's incoming and outgoing traffic exceeds the threshold. 
* HEALTH - Spillover occurs when the percentage of weights of the services that are UP drops below the threshold.
For example, if services svc1, svc2, and svc3 are bound to a virtual server, with weights 1, 2, and 3, and the spillover threshold is 50%, spillover occurs if svc1 and svc3 or svc2 and svc3 transition to DOWN. 
* NONE - Spillover does not occur. 
Possible values = CONNECTION, DYNAMICCONNECTION, BANDWIDTH, HEALTH, NONE

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 65
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sopersistence
If spillover occurs, maintain source IP address based persistence for both primary and backup virtual servers. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 66
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sopersistencetimeout
Timeout for spillover persistence, in minutes.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 67
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -healththreshold
Threshold in percent of active services below which vserver state is made down.
If this threshold is 0, vserver state will be up even if one bound service is up.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 68
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sobackupaction
Action to be performed if spillover is to take effect, but no backup chain to spillover is usable or exists. 
Possible values = DROP, ACCEPT, REDIRECT

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 69
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -redirectportrewrite
Rewrite the port and change the protocol to ensure successful HTTP redirects from services. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 70
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -downstateflush
Flush all active transactions associated with a virtual server whose state transitions from UP to DOWN.
Do not enable this option for applications that must complete their transactions. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 71
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -insertvserveripport
Insert an HTTP header, whose value is the IP address and port number of the virtual server, before forwarding a request to the server.
The format of the header is \<vipHeader\>: \<virtual server IP address\>_\<port number \>, where vipHeader is the name that you specify for the header.
If the virtual server has an IPv6 address, the address in the header is enclosed in brackets (\[ and \]) to separate it from the port number.
If you have mapped an IPv4 address to a virtual server's IPv6 address, the value of this parameter determines which IP address is inserted in the header, as follows: 
* VIPADDR - Insert the IP address of the virtual server in the HTTP header regardless of whether the virtual server has an IPv4 address or an IPv6 address.
A mapped IPv4 address, if configured, is ignored. 
* V6TOV4MAPPING - Insert the IPv4 address that is mapped to the virtual server's IPv6 address.
If a mapped IPv4 address is not configured, insert the IPv6 address. 
* OFF - Disable header insertion. 
Possible values = OFF, VIPADDR, V6TOV4MAPPING

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 72
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -vipheader
Name for the inserted header.
The default name is vip-header.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 73
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -disableprimaryondown
If the primary virtual server goes down, do not allow it to return to primary status until manually enabled. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 74
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -push
Process traffic with the push virtual server that is bound to this load balancing virtual server. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 75
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -pushmulticlients
Allow multiple Web 2.0 connections from the same client to connect to the virtual server and expect updates. 
Possible values = YES, NO

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 76
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -listenpolicy
Expression identifying traffic accepted by the virtual server.
Can be either an expression (for example, CLIENT.IP.DST.IN_SUBNET(192.0.2.0/24) or the name of a named expression.
In the above example, the virtual server accepts all requests whose destination IP address is in the 192.0.2.0/24 subnet.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 77
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -listenpriority
Integer specifying the priority of the listen policy.
A higher number specifies a lower priority.
If a request matches the listen policies of more than one virtual server the virtual server whose listen policy has the highest priority (the lowest priority number) accepts the request.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 78
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -comment
Any comments that you might want to associate with the virtual server.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 79
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -oracleserverversion
Oracle server version. 
Possible values = 10G, 11G

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 80
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -mssqlserverversion
For a load balancing virtual server of type MSSQL, the Microsoft SQL Server version.
Set this parameter if you expect some clients to run a version different from the version of the database.
This setting provides compatibility between the client-side and server-side connections by ensuring that all communication conforms to the server's version. 
Possible values = 70, 2000, 2000SP1, 2005, 2008, 2008R2, 2012, 2014

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 81
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -rhistate
Route Health Injection (RHI) functionality of the NetSaler appliance for advertising the route of the VIP address associated with the virtual server.
When Vserver RHI Level (RHI) parameter is set to VSVR_CNTRLD, the following are different RHI behaviors for the VIP address on the basis of RHIstate (RHI STATE) settings on the virtual servers associated with the VIP address: 
* If you set RHI STATE to PASSIVE on all virtual servers, the Citrix ADC always advertises the route for the VIP address. 
* If you set RHI STATE to ACTIVE on all virtual servers, the Citrix ADC advertises the route for the VIP address if at least one of the associated virtual servers is in UP state. 
* If you set RHI STATE to ACTIVE on some and PASSIVE on others, the Citrix ADC advertises the route for the VIP address if at least one of the associated virtual servers, whose RHI STATE set to ACTIVE, is in UP state. 
Possible values = PASSIVE, ACTIVE

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 82
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -newservicerequest
Number of requests, or percentage of the load on existing services, by which to increase the load on a new service at each interval in slow-start mode.
A non-zero value indicates that slow-start is applicable.
A zero value indicates that the global RR startup parameter is applied.
Changing the value to zero will cause services currently in slow start to take the full traffic as determined by the LB method.
Subsequently, any new services added will use the global RR factor.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 83
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -newservicerequestunit
Units in which to increment load at each interval in slow-start mode. 
Possible values = PER_SECOND, PERCENT

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 84
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -newservicerequestincrementinterval
Interval, in seconds, between successive increments in the load on a new service or a service whose state has just changed from DOWN to UP.
A value of 0 (zero) specifies manual slow start.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 85
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -persistavpno
Persist AVP number for Diameter Persistency. 
In case this AVP is not defined in Base RFC 3588 and it is nested inside a Grouped AVP, 
define a sequence of AVP numbers (max 3) in order of parent to child.
So say persist AVP number X 
is nested inside AVP Y which is nested in Z, then define the list as Z Y X.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 86
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -recursionavailable
When set to YES, this option causes the DNS replies from this vserver to have the RA bit turned on.
Typically one would set this option to YES, when the vserver is load balancing a set of DNS servers thatsupport recursive queries. 
Possible values = YES, NO

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 87
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -retainconnectionsoncluster
This option enables you to retain existing connections on a node joining a Cluster system or when a node is being configured for passive timeout.
By default, this option is disabled. 
Possible values = YES, NO

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 88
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
Position: 89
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
File Name : Invoke-ADCUnsetLbvserver
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lb/lbvserver
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

