# Invoke-ADCUnsetSslocspresponder

## SYNOPSIS
Unset SSL configuration Object.

## SYNTAX

```
Invoke-ADCUnsetSslocspresponder [[-Name] <String>] [[-trustresponder] <Boolean>]
 [[-insertclientcert] <Boolean>] [[-cache] <Boolean>] [[-cachetimeout] <Boolean>] [[-batchingdepth] <Boolean>]
 [[-batchingdelay] <Boolean>] [[-resptimeout] <Boolean>] [[-ocspurlresolvetimeout] <Boolean>]
 [[-respondercert] <Boolean>] [[-producedattimeskew] <Boolean>] [[-signingcert] <Boolean>]
 [[-usenonce] <Boolean>] [[-httpmethod] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for OCSP responser resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetSslocspresponder -name <string>
```

An example how to unset sslocspresponder configuration Object(s).

## PARAMETERS

### -Name
Name for the OCSP responder.
Cannot begin with a hash (#) or space character and must contain only ASCII alphanumeric, underscore (_), hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the responder is created.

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

### -trustresponder
A certificate to use to validate OCSP responses.
Alternatively, if -trustResponder is specified, no verification will be done on the reponse.
If both are omitted, only the response times (producedAt, lastUpdate, nextUpdate) will be verified.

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

### -insertclientcert
Include the complete client certificate in the OCSP request. 
Possible values = YES, NO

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

### -cache
Enable caching of responses.
Caching of responses received from the OCSP responder enables faster responses to the clients and reduces the load on the OCSP responder. 
Possible values = ENABLED, DISABLED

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

### -cachetimeout
Timeout for caching the OCSP response.
After the timeout, the Citrix ADC sends a fresh request to the OCSP responder for the certificate status.
If a timeout is not specified, the timeout provided in the OCSP response applies.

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

### -batchingdepth
Number of client certificates to batch together into one OCSP request.
Batching avoids overloading the OCSP responder.
A value of 1 signifies that each request is queried independently.
For a value greater than 1, specify a timeout (batching delay) to avoid inordinately delaying the processing of a single certificate.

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

### -batchingdelay
Maximum time, in milliseconds, to wait to accumulate OCSP requests to batch.
Does not apply if the Batching Depth is 1.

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

### -resptimeout
Time, in milliseconds, to wait for an OCSP response.
When this time elapses, an error message appears or the transaction is forwarded, depending on the settings on the virtual server.
Includes Batching Delay time.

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

### -ocspurlresolvetimeout
Time, in milliseconds, to wait for an OCSP URL Resolution.
When this time elapses, an error message appears or the transaction is forwarded, depending on the settings on the virtual server.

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

### -respondercert
.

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

### -producedattimeskew
Time, in seconds, for which the Citrix ADC waits before considering the response as invalid.
The response is considered invalid if the Produced At time stamp in the OCSP response exceeds or precedes the current Citrix ADC clock time by the amount of time specified.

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

### -signingcert
Certificate-key pair that is used to sign OCSP requests.
If this parameter is not set, the requests are not signed.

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

### -usenonce
Enable the OCSP nonce extension, which is designed to prevent replay attacks. 
Possible values = YES, NO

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

### -httpmethod
HTTP method used to send ocsp request.
POST is the default httpmethod.
If request length is \> 255, POST wil be used even if GET is set as httpMethod. 
Possible values = GET, POST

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
File Name : Invoke-ADCUnsetSslocspresponder
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslocspresponder
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

