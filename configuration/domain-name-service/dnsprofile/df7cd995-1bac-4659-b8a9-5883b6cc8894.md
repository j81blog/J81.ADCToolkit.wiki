# Invoke-ADCAddDnsprofile

## SYNOPSIS
Add Domain Name Service configuration Object.

## SYNTAX

```
Invoke-ADCAddDnsprofile [-Dnsprofilename] <String> [[-Dnsquerylogging] <String>]
 [[-Dnsanswerseclogging] <String>] [[-Dnsextendedlogging] <String>] [[-Dnserrorlogging] <String>]
 [[-Cacherecords] <String>] [[-Cachenegativeresponses] <String>] [[-Dropmultiqueryrequest] <String>]
 [[-Cacheecsresponses] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for DNS profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddDnsprofile -dnsprofilename <string>
```

An example how to add dnsprofile configuration Object(s).

## PARAMETERS

### -Dnsprofilename
Name of the DNS profile.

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

### -Dnsquerylogging
DNS query logging; if enabled, DNS query information such as DNS query id, DNS query flags, DNS domain name and DNS query type will be logged. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dnsanswerseclogging
DNS answer section; if enabled, answer section in the response will be logged. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dnsextendedlogging
DNS extended logging; if enabled, authority and additional section in the response will be logged. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dnserrorlogging
DNS error logging; if enabled, whenever error is encountered in DNS module reason for the error will be logged. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cacherecords
Cache resource records in the DNS cache.
Applies to resource records obtained through proxy configurations only.
End resolver and forwarder configurations always cache records in the DNS cache, and you cannot disable this behavior.
When you disable record caching, the appliance stops caching server responses.
However, cached records are not flushed.
The appliance does not serve requests from the cache until record caching is enabled again. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cachenegativeresponses
Cache negative responses in the DNS cache.
When disabled, the appliance stops caching negative responses except referral records.
This applies to all configurations - proxy, end resolver, and forwarder.
However, cached responses are not flushed.
The appliance does not serve negative responses from the cache until this parameter is enabled again. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dropmultiqueryrequest
Drop the DNS requests containing multiple queries.
When enabled, DNS requests containing multiple queries will be dropped.
In case of proxy configuration by default the DNS request containing multiple queries is forwarded to the backend and in case of ADNS and Resolver configuration NOCODE error response will be sent to the client. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cacheecsresponses
Cache DNS responses with EDNS Client Subnet(ECS) option in the DNS cache.
When disabled, the appliance stops caching responses with ECS option.
This is relevant to proxy configuration.
Enabling/disabling support of ECS option when Citrix ADC is authoritative for a GSLB domain is supported using a knob in GSLB vserver.
In all other modes, ECS option is ignored. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created dnsprofile item.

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
File Name : Invoke-ADCAddDnsprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/dns/dnsprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

