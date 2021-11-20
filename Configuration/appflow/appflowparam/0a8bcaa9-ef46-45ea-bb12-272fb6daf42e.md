---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCUpdateAppflowparam

## SYNOPSIS
Update Appflow configuration Object.

## SYNTAX

```
Invoke-ADCUpdateAppflowparam [[-Templaterefresh] <Double>] [[-Appnamerefresh] <Double>]
 [[-Flowrecordinterval] <Double>] [[-Securityinsightrecordinterval] <Double>] [[-Udppmtu] <Double>]
 [[-Httpurl] <String>] [[-Aaausername] <String>] [[-Httpcookie] <String>] [[-Httpreferer] <String>]
 [[-Httpmethod] <String>] [[-Httphost] <String>] [[-Httpuseragent] <String>] [[-Clienttrafficonly] <String>]
 [[-Httpcontenttype] <String>] [[-Httpauthorization] <String>] [[-Httpvia] <String>]
 [[-Httpxforwardedfor] <String>] [[-Httplocation] <String>] [[-Httpsetcookie] <String>]
 [[-Httpsetcookie2] <String>] [[-Connectionchaining] <String>] [[-Httpdomain] <String>]
 [[-Skipcacheredirectionhttptransaction] <String>] [[-Identifiername] <String>]
 [[-Identifiersessionname] <String>] [[-Observationdomainid] <Double>] [[-Observationdomainname] <String>]
 [[-Subscriberawareness] <String>] [[-Subscriberidobfuscation] <String>]
 [[-Subscriberidobfuscationalgo] <String>] [[-Gxsessionreporting] <String>]
 [[-Securityinsighttraffic] <String>] [[-Cacheinsight] <String>] [[-Videoinsight] <String>]
 [[-Httpquerywithurl] <String>] [[-Urlcategory] <String>] [[-Lsnlogging] <String>] [[-Cqareporting] <String>]
 [[-Emailaddress] <String>] [[-Usagerecordinterval] <Double>] [[-Websaasappusagereporting] <String>]
 [[-Metrics] <String>] [[-Events] <String>] [[-Auditlogs] <String>] [[-Observationpointid] <Double>]
 [[-Distributedtracing] <String>] [[-Disttracingsamplingrate] <Double>] [[-Tcpattackcounterinterval] <Double>]
 [[-Logstreamovernsip] <String>] [[-Analyticsauthtoken] <String>] [[-Timeseriesovernsip] <String>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for AppFlow parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateAppflowparam
```

An example how to update appflowparam configuration Object(s).

## PARAMETERS

### -Templaterefresh
Refresh interval, in seconds, at which to export the template data.
Because data transmission is in UDP, the templates must be resent at regular intervals.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Appnamerefresh
Interval, in seconds, at which to send Appnames to the configured collectors.
Appname refers to the name of an entity (virtual server, service, or service group) in the Citrix ADC.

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

### -Flowrecordinterval
Interval, in seconds, at which to send flow records to the configured collectors.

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

### -Securityinsightrecordinterval
Interval, in seconds, at which to send security insight flow records to the configured collectors.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Udppmtu
MTU, in bytes, for IPFIX UDP packets.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Httpurl
Include the http URL that the Citrix ADC received from the client. 
Possible values = ENABLED, DISABLED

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

### -Aaausername
Enable AppFlow AAA Username logging. 
Possible values = ENABLED, DISABLED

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

### -Httpcookie
Include the cookie that was in the HTTP request the appliance received from the client. 
Possible values = ENABLED, DISABLED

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

### -Httpreferer
Include the web page that was last visited by the client. 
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

### -Httpmethod
Include the method that was specified in the HTTP request that the appliance received from the client. 
Possible values = ENABLED, DISABLED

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

### -Httphost
Include the host identified in the HTTP request that the appliance received from the client. 
Possible values = ENABLED, DISABLED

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

### -Httpuseragent
Include the client application through which the HTTP request was received by the Citrix ADC. 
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

### -Clienttrafficonly
Generate AppFlow records for only the traffic from the client. 
Possible values = YES, NO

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

### -Httpcontenttype
Include the HTTP Content-Type header sent from the server to the client to determine the type of the content sent. 
Possible values = ENABLED, DISABLED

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

### -Httpauthorization
Include the HTTP Authorization header information. 
Possible values = ENABLED, DISABLED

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

### -Httpvia
Include the httpVia header which contains the IP address of proxy server through which the client accessed the server. 
Possible values = ENABLED, DISABLED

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

### -Httpxforwardedfor
Include the httpXForwardedFor header, which contains the original IP Address of the client using a proxy server to access the server. 
Possible values = ENABLED, DISABLED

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

### -Httplocation
Include the HTTP location headers returned from the HTTP responses. 
Possible values = ENABLED, DISABLED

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

### -Httpsetcookie
Include the Set-cookie header sent from the server to the client in response to a HTTP request. 
Possible values = ENABLED, DISABLED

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

### -Httpsetcookie2
Include the Set-cookie header sent from the server to the client in response to a HTTP request. 
Possible values = ENABLED, DISABLED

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

### -Connectionchaining
Enable connection chaining so that the client server flows of a connection are linked.
Also the connection chain ID is propagated across Citrix ADCs, so that in a multi-hop environment the flows belonging to the same logical connection are linked.
This id is also logged as part of appflow record. 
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

### -Httpdomain
Include the http domain request to be exported. 
Possible values = ENABLED, DISABLED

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

### -Skipcacheredirectionhttptransaction
Skip Cache http transaction.
This HTTP transaction is specific to Cache Redirection module.
In Case of Cache Miss there will be another HTTP transaction initiated by the cache server. 
Possible values = ENABLED, DISABLED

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

### -Identifiername
Include the stream identifier name to be exported. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Identifiersessionname
Include the stream identifier session name to be exported. 
Possible values = ENABLED, DISABLED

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

### -Observationdomainid
An observation domain groups a set of Citrix ADCs based on deployment: cluster, HA etc.
A unique Observation Domain ID is required to be assigned to each such group.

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

### -Observationdomainname
Name of the Observation Domain defined by the observation domain ID.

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

### -Subscriberawareness
Enable this option for logging end user MSISDN in L4/L7 appflow records. 
Possible values = ENABLED, DISABLED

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

### -Subscriberidobfuscation
Enable this option for obfuscating MSISDN in L4/L7 appflow records. 
Possible values = ENABLED, DISABLED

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

### -Subscriberidobfuscationalgo
Algorithm(MD5 or SHA256) to be used for obfuscating MSISDN. 
Possible values = MD5, SHA256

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

### -Gxsessionreporting
Enable this option for Gx session reporting. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Securityinsighttraffic
Enable/disable the feature individually on appflow action. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 33
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cacheinsight
Flag to determine whether cache records need to be exported or not.
If this flag is true and IC is enabled, cache records are exported instead of L7 HTTP records. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 34
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Videoinsight
Enable/disable the feature individually on appflow action. 
Possible values = ENABLED, DISABLED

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

### -Httpquerywithurl
Include the HTTP query segment along with the URL that the Citrix ADC received from the client. 
Possible values = ENABLED, DISABLED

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

### -Urlcategory
Include the URL category record. 
Possible values = ENABLED, DISABLED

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

### -Lsnlogging
On enabling this option, the Citrix ADC will send the Large Scale Nat(LSN) records to the configured collectors. 
Possible values = ENABLED, DISABLED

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

### -Cqareporting
TCP CQA reporting enable/disable knob. 
Possible values = ENABLED, DISABLED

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

### -Emailaddress
Enable AppFlow user email-id logging. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 40
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Usagerecordinterval
On enabling this option, the NGS will send bandwidth usage record to configured collectors.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 41
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Websaasappusagereporting
On enabling this option, NGS will send data used by Web/saas app at the end of every HTTP transaction to configured collectors. 
Possible values = ENABLED, DISABLED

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

### -Metrics
Enable Citrix ADC Stats to be sent to the Telemetry Agent. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 43
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Events
Enable Events to be sent to the Telemetry Agent. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 44
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Auditlogs
Enable Auditlogs to be sent to the Telemetry Agent. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 45
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Observationpointid
An observation point ID is identifier for the NetScaler from which appflow records are being exported.
By default, the NetScaler IP is the observation point ID.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 46
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Distributedtracing
Enable generation of the distributed tracing templates in the Appflow records. 
Possible values = ENABLED, DISABLED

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

### -Disttracingsamplingrate
Sampling rate for Distributed Tracing.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 48
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tcpattackcounterinterval
Interval, in seconds, at which to send tcp attack counters to the configured collectors.
If 0 is configured, the record is not sent.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 49
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Logstreamovernsip
To use the Citrix ADC IP to send Logstream records instead of the SNIP. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 50
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Analyticsauthtoken
Authentication token to be set by the agent.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 51
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Timeseriesovernsip
To use the Citrix ADC IP to send Time series data such as metrics and events, instead of the SNIP. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 52
Default value: None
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
File Name : Invoke-ADCUpdateAppflowparam
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appflow/appflowparam/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

