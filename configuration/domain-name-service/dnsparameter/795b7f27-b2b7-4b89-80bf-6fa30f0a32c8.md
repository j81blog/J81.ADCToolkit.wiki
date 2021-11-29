# Invoke-ADCUnsetDnsparameter

## SYNOPSIS
Unset Domain Name Service configuration Object.

## SYNTAX

```
Invoke-ADCUnsetDnsparameter [[-retries] <Boolean>] [[-minttl] <Boolean>] [[-maxttl] <Boolean>]
 [[-cacherecords] <Boolean>] [[-namelookuppriority] <Boolean>] [[-recursion] <Boolean>]
 [[-resolutionorder] <Boolean>] [[-dnssec] <Boolean>] [[-maxpipeline] <Boolean>] [[-dnsrootreferral] <Boolean>]
 [[-dns64timeout] <Boolean>] [[-ecsmaxsubnets] <Boolean>] [[-maxnegcachettl] <Boolean>]
 [[-cachehitbypass] <Boolean>] [[-maxcachesize] <Boolean>] [[-maxnegativecachesize] <Boolean>]
 [[-cachenoexpire] <Boolean>] [[-splitpktqueryprocessing] <Boolean>] [[-cacheecszeroprefix] <Boolean>]
 [[-maxudppacketsize] <Boolean>] [[-nxdomainratelimitthreshold] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for DNS parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetDnsparameter
```

An example how to unset dnsparameter configuration Object(s).

## PARAMETERS

### -retries
Maximum number of retry attempts when no response is received for a query sent to a name server.
Applies to end resolver and forwarder configurations.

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

### -minttl
Minimum permissible time to live (TTL) for all records cached in the DNS cache by DNS proxy, end resolver, and forwarder configurations.
If the TTL of a record that is to be cached is lower than the value configured for minTTL, the TTL of the record is set to the value of minTTL before caching.
When you modify this setting, the new value is applied only to those records that are cached after the modification.
The TTL values of existing records are not changed.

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

### -maxttl
Maximum time to live (TTL) for all records cached in the DNS cache by DNS proxy, end resolver, and forwarder configurations.
If the TTL of a record that is to be cached is higher than the value configured for maxTTL, the TTL of the record is set to the value of maxTTL before caching.
When you modify this setting, the new value is applied only to those records that are cached after the modification.
The TTL values of existing records are not changed.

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

### -cacherecords
Cache resource records in the DNS cache.
Applies to resource records obtained through proxy configurations only.
End resolver and forwarder configurations always cache records in the DNS cache, and you cannot disable this behavior.
When you disable record caching, the appliance stops caching server responses.
However, cached records are not flushed.
The appliance does not serve requests from the cache until record caching is enabled again. 
Possible values = YES, NO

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

### -namelookuppriority
Type of lookup (DNS or WINS) to attempt first.
If the first-priority lookup fails, the second-priority lookup is attempted.
Used only by the SSL VPN feature. 
Possible values = WINS, DNS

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

### -recursion
Function as an end resolver and recursively resolve queries for domains that are not hosted on the Citrix ADC.
Also resolve queries recursively when the external name servers configured on the appliance (for a forwarder configuration) are unavailable.
When external name servers are unavailable, the appliance queries a root server and resolves the request recursively, as it does for an end resolver configuration. 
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

### -resolutionorder
Type of DNS queries (A, AAAA, or both) to generate during the routine functioning of certain Citrix ADC features, such as SSL VPN, cache redirection, and the integrated cache.
The queries are sent to the external name servers that are configured for the forwarder function.
If you specify both query types, you can also specify the order.
Available settings function as follows: 
* OnlyAQuery.
Send queries for IPv4 address records (A records) only. 
* OnlyAAAAQuery.
Send queries for IPv6 address records (AAAA records) instead of queries for IPv4 address records (A records). 
* AThenAAAAQuery.
Send a query for an A record, and then send a query for an AAAA record if the query for the A record results in a NODATA response from the name server. 
* AAAAThenAQuery.
Send a query for an AAAA record, and then send a query for an A record if the query for the AAAA record results in a NODATA response from the name server. 
Possible values = OnlyAQuery, OnlyAAAAQuery, AThenAAAAQuery, AAAAThenAQuery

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

### -dnssec
Enable or disable the Domain Name System Security Extensions (DNSSEC) feature on the appliance.
Note: Even when the DNSSEC feature is enabled, forwarder configurations (used by internal Citrix ADC features such as SSL VPN and Cache Redirection for name resolution) do not support the DNSSEC OK (DO) bit in the EDNS0 OPT header. 
Possible values = ENABLED, DISABLED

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

### -maxpipeline
Maximum number of concurrent DNS requests to allow on a single client connection, which is identified by the \<clientip:port\>-\<vserver ip:port\> tuple.
A value of 0 (zero) applies no limit to the number of concurrent DNS requests allowed on a single client connection.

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

### -dnsrootreferral
Send a root referral if a client queries a domain name that is unrelated to the domains configured/cached on the Citrix ADC.
If the setting is disabled, the appliance sends a blank response instead of a root referral.
Applicable to domains for which the appliance is authoritative.
Disable the parameter when the appliance is under attack from a client that is sending a flood of queries for unrelated domains. 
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

### -dns64timeout
While doing DNS64 resolution, this parameter specifies the time to wait before sending an A query if no response is received from backend DNS server for AAAA query.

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

### -ecsmaxsubnets
Maximum number of subnets that can be cached corresponding to a single domain.
Subnet caching will occur for responses with EDNS Client Subnet (ECS) option.
Caching of such responses can be disabled using DNS profile settings.
A value of zero indicates that the number of subnets cached is limited only by existing memory constraints.
The default value is zero.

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

### -maxnegcachettl
Maximum time to live (TTL) for all negative records ( NXDONAIN and NODATA ) cached in the DNS cache by DNS proxy, end resolver, and forwarder configurations.
If the TTL of a record that is to be cached is higher than the value configured for maxnegcacheTTL, the TTL of the record is set to the value of maxnegcacheTTL before caching.
When you modify this setting, the new value is applied only to those records that are cached after the modification.
The TTL values of existing records are not changed.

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

### -cachehitbypass
This parameter is applicable only in proxy mode and if this parameter is enabled we will forward all the client requests to the backend DNS server and the response served will be cached on Citrix ADC. 
Possible values = ENABLED, DISABLED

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

### -maxcachesize
Maximum memory, in megabytes, that can be used for dns caching per Packet Engine.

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

### -maxnegativecachesize
Maximum memory, in megabytes, that can be used for caching of negative DNS responses per packet engine.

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

### -cachenoexpire
If this flag is set to YES, the existing entries in cache do not age out.
On reaching the max limit the cache records are frozen. 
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

### -splitpktqueryprocessing
Processing requests split across multiple packets. 
Possible values = ALLOW, DROP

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

### -cacheecszeroprefix
Cache ECS responses with a Scope Prefix length of zero.
Such a cached response will be used for all queries with this domain name and any subnet.
When disabled, ECS responses with Scope Prefix length of zero will be cached, but not tied to any subnet.
This option has no effect if caching of ECS responses is disabled in the corresponding DNS profile. 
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

### -maxudppacketsize
Maximum UDP packet size that can be handled by Citrix ADC.
This is the value advertised by Citrix ADC when responding as an authoritative server and it is also used when Citrix ADC queries other name servers as a forwarder.
When acting as a proxy, requests from clients are limited by this parameter - if a request contains a size greater than this value in the OPT record, it will be replaced.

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

### -nxdomainratelimitthreshold
Rate limit threshold for Non-Existant domain (NXDOMAIN) responses generated from Citrix ADC.
Once the threshold is breached, DNS queries leading to NXDOMAIN response will be dropped.
This threshold will not be applied for NXDOMAIN responses got from the backend.
The threshold will be applied per packet engine and per second.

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
File Name : Invoke-ADCUnsetDnsparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/dns/dnsparameter
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

